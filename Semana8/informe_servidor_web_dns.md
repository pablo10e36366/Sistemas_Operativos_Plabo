# Semana 8 — Servidor web y servidor DNS

**Instituto:** Instituto Sudamericano  
**Carrera:** Desarrollo de Software  
**Asignatura:** Sistemas Operativos  
**Estudiante:** Pablo Ortega  
**Curso:** cuarto semestre  
**Grupo:** 3  
**Fecha:** 7 de diciembre de 2026  
**Tema:** funcionamiento, configuración y relación entre un servidor web y un servidor DNS.

## 1. Introducción y objetivo

Para abrir una página mediante su nombre intervienen distintos servicios: DNS permite encontrar la dirección del servidor y el servicio web entrega el contenido solicitado. Este informe explica esa relación, compara Apache y Nginx y desarrolla ejemplos de instalación, sitios virtuales, certificados, registros de actividad y zonas DNS.

El objetivo es comprender el recorrido desde que se escribe un dominio en el navegador hasta que aparece la página, identificando los protocolos, archivos y comandos que participan.

**Alcance:** investigación documental con ejemplos propuestos para Ubuntu Server. Los comandos y las configuraciones son material de estudio: no se presentan como operaciones ejecutadas ni se incluyen salidas o capturas simuladas.

## 2. Comunicación cliente-servidor: HTTP y HTTPS

El navegador actúa como cliente. Solicita un recurso, por ejemplo `/index.html`, y el servidor responde con un código de estado, cabeceras y, cuando corresponde, contenido. Los archivos CSS, JavaScript e imágenes pueden requerir solicitudes adicionales.

| Característica | HTTP | HTTPS |
|---|---|---|
| Puerto predeterminado | 80 | 443 |
| Protección del transporte | No incorpora cifrado por sí mismo | Utiliza TLS para cifrado, integridad y autenticación del servidor |
| URL de ejemplo | `http://www.ejemplo.com/` | `https://www.ejemplo.com/` |
| Certificado del servidor | No utiliza un certificado TLS para la conexión HTTP simple | El cliente verifica el certificado durante el establecimiento de TLS |

Ejemplo de solicitud en HTTP/1.1:

~~~http
GET /index.html HTTP/1.1
Host: www.ejemplo.com
~~~

El nombre de host permite seleccionar el sitio cuando una misma IP aloja varios. Un resultado `200` indica que la petición se atendió correctamente; `404` que no se encontró el recurso solicitado y `500` que ocurrió un error interno del servidor.

En HTTPS, TLS se establece antes de intercambiar la solicitud HTTP protegida. El navegador comprueba, entre otros aspectos, el nombre del certificado, su vigencia y su cadena de confianza. HTTPS protege la comunicación, pero no certifica que el contenido del sitio sea honesto.

HTTP/1.1 y HTTP/2 usan normalmente TCP. HTTP/3 emplea QUIC sobre UDP; por tanto, no debe afirmarse que toda comunicación HTTPS utiliza exclusivamente TCP.

Fuentes: [IETF, semántica de HTTP](https://www.rfc-editor.org/rfc/rfc9110.html) y [HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html).

## 3. Apache y Nginx: qué son y en qué se diferencian

Apache HTTP Server y Nginx son programas que atienden solicitudes web. Pueden entregar archivos estáticos y trabajar con aplicaciones que generan contenido dinámico; también pueden actuar como proxy inverso.

| Aspecto | Apache HTTP Server | Nginx |
|---|---|---|
| Organización | Configuración modular y módulos de multiprocesamiento, llamados MPM | Procesos trabajadores con tratamiento de conexiones orientado a eventos |
| Concurrencia | Depende del MPM seleccionado: por ejemplo, event, worker o prefork | Arquitectura asíncrona adecuada para gestionar numerosas conexiones |
| Configuración de sitios | Bloques `<VirtualHost>` y directivas como `ServerName` y `DocumentRoot` | Bloques `server` y directivas como `server_name` y `root` |
| Configuración por directorio | Puede utilizar `.htaccess` si `AllowOverride` lo permite | No interpreta archivos `.htaccess`; las reglas se definen en su configuración |
| Contenido dinámico | Puede integrarse con módulos o delegar a procesos externos | Habitualmente delega en servicios como PHP-FPM o servidores de aplicaciones |
| Elección | Depende de la aplicación, los módulos, la administración y las pruebas del entorno | Depende de los mismos criterios y de su función como servidor o proxy |

No es correcto reducir la comparación a “Apache crea siempre un proceso por conexión” ni asegurar que uno sea más rápido en cualquier situación.

En los paquetes habituales de Ubuntu, las configuraciones principales se encuentran bajo `/etc/apache2/` y `/etc/nginx/`. La carpeta del sitio depende de `DocumentRoot` o `root`, no del nombre del programa.

Fuentes: [MPM de Apache](https://httpd.apache.org/docs/2.4/mpm.html), [guía de Nginx](https://nginx.org/en/docs/beginners_guide.html) y [selección de servidores en Nginx](https://nginx.org/en/docs/http/request_processing.html).

## 4. Instalación y publicación de una página en Ubuntu

### 4.1. Supuesto del ejemplo

Se propone un laboratorio donde un equipo Ubuntu tiene la IP **192.168.56.10** y ejecuta Apache y BIND9. El dominio de prueba será **grupo3.test**.

Esa IP no se ha comprobado en una máquina del estudiante: debe sustituirse por la dirección real del laboratorio. El cliente y el servidor necesitan conectividad entre sí. El sufijo `.test` está reservado para pruebas y no es un dominio público registrable.

### 4.2. Instalar Apache

~~~bash
sudo apt update
sudo apt install apache2
sudo systemctl enable --now apache2
systemctl status apache2 --no-pager
~~~

`apt update` actualiza el índice de paquetes. La instalación incorpora el servidor y sus dependencias; `enable --now` solicita su inicio y su habilitación al arrancar el sistema.

El sitio predeterminado de Apache en Ubuntu utiliza normalmente `/var/www/html`. En este ejemplo se propone una carpeta propia:

~~~bash
sudo install -d -m 0755 /var/www/grupo3
sudo tee /var/www/grupo3/index.html >/dev/null <<'HTML'
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>Grupo 3: servidor web y DNS</title>
</head>
<body>
  <h1>Servidor web del Grupo 3</h1>
  <p>Informe de Sistemas Operativos — Pablo Ortega.</p>
</body>
</html>
HTML
~~~

`install -d` crea el directorio con permisos de lectura y recorrido adecuados. `tee`, ejecutado con privilegios, escribe el archivo HTML. No se necesitan permisos `777` para publicar esta página estática.

### 4.3. Configurar y habilitar el sitio

Crear `/etc/apache2/sites-available/grupo3.conf` con el siguiente contenido:

~~~apache
<VirtualHost *:80>
    ServerName www.grupo3.test
    ServerAlias grupo3.test
    DocumentRoot /var/www/grupo3

    <Directory /var/www/grupo3>
        Options -Indexes
        AllowOverride None
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/grupo3_error.log
    CustomLog ${APACHE_LOG_DIR}/grupo3_access.log combined
</VirtualHost>
~~~

`ServerName` identifica el sitio y `ServerAlias` añade otro nombre para el mismo contenido. `DocumentRoot` indica su carpeta. `Options -Indexes` evita listar automáticamente el directorio cuando falta un archivo de índice.

Después de guardar:

~~~bash
sudo a2ensite grupo3.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
~~~

Se debe recargar solo si la validación termina correctamente. `a2ensite` habilita la configuración mediante un enlace en `sites-enabled`; no crea el HTML ni los registros DNS.

Para comprobar únicamente el servidor web, aun sin configurar el DNS del cliente:

~~~bash
curl --resolve www.grupo3.test:80:192.168.56.10 http://www.grupo3.test/
~~~

`--resolve` fuerza para esa petición el destino IP conservando el nombre del sitio. Esta prueba **omite la resolución DNS normal**; no demuestra que BIND esté funcionando.

Para estudiar Nginx como alternativa, su paquete se instala con `sudo apt install nginx` y su configuración se valida con `sudo nginx -t`. No deben iniciarse Apache y Nginx intentando ocupar la misma combinación IP:puerto; se necesita otra máquina, otro puerto o una configuración de proxy deliberada.

Fuentes: [instalación de Apache en Ubuntu](https://ubuntu.com/server/docs/how-to/web-services/install-apache2/), [configuración y DocumentRoot](https://ubuntu.com/server/docs/how-to/web-services/configure-apache2-settings/) y [nombres reservados para pruebas](https://www.rfc-editor.org/rfc/rfc2606.html).

## 5. Sitios virtuales: varios sitios en un servidor

Un virtual host permite alojar varios sitios en una misma instancia de Apache. Cada sitio puede tener su nombre, carpeta y registros de actividad, aunque comparta IP y puerto con otros.

Por ejemplo:

| Nombre del sitio | IP del servidor | Carpeta propuesta |
|---|---|---|
| `www.grupo3.test` | 192.168.56.10 | `/var/www/grupo3` |
| `biblioteca.grupo3.test` | 192.168.56.10 | `/var/www/biblioteca` |

Para el segundo sitio se necesita crear su contenido y un archivo de configuración propio, por ejemplo `biblioteca.conf`:

~~~apache
<VirtualHost *:80>
    ServerName biblioteca.grupo3.test
    DocumentRoot /var/www/biblioteca
    ErrorLog ${APACHE_LOG_DIR}/biblioteca_error.log
    CustomLog ${APACHE_LOG_DIR}/biblioteca_access.log combined
</VirtualHost>
~~~

Ambos nombres deben resolver a la dirección adecuada. Apache compara el nombre de la solicitud con los sitios configurados. En HTTPS también interviene SNI durante TLS para seleccionar la configuración y el certificado correspondientes.

Cambiar solo el DNS no crea un sitio virtual. Crear un virtual host tampoco registra automáticamente su nombre en DNS.

Fuente: [Apache, sitios virtuales basados en nombres](https://httpd.apache.org/docs/2.4/vhosts/name-based.html).

## 6. Certificados HTTPS y registros del servidor

### 6.1. Certificados

Un certificado vincula un nombre con una clave pública. La clave privada correspondiente debe protegerse y nunca publicarse en el repositorio del informe.

Para un dominio público bajo control del administrador se puede utilizar una autoridad como Let's Encrypt, que comprueba el control del dominio mediante ACME. Después se configura HTTPS, se comprueba la renovación y se puede redirigir HTTP a HTTPS.

No basta con abrir el puerto 443: hacen falta la configuración TLS, un certificado válido para el nombre y su clave. El dominio de laboratorio `grupo3.test` no puede obtener un certificado público normal de Let's Encrypt. Para ese laboratorio puede utilizarse una CA local de confianza o un certificado autofirmado, que generará advertencias si el cliente no confía en él.

Fuente: [Let's Encrypt, funcionamiento y validación del dominio](https://letsencrypt.org/how-it-works/).

### 6.2. Logs

Los logs ayudan a distinguir problemas de acceso, contenido, permisos y aplicación.

| Archivo o mecanismo | Información |
|---|---|
| `/var/log/apache2/access.log` | Accesos que utilicen la configuración de registro predeterminada |
| `/var/log/apache2/error.log` | Errores y avisos según la configuración del servidor |
| `/var/log/apache2/grupo3_access.log` | Peticiones del virtual host del ejemplo |
| `/var/log/apache2/grupo3_error.log` | Errores del mismo virtual host |
| `/var/log/nginx/access.log` y `error.log` | Rutas habituales de registro en Nginx, configurables |

Ejemplos de consulta:

~~~bash
sudo tail -n 20 /var/log/apache2/access.log
sudo tail -f /var/log/apache2/grupo3_access.log
sudo tail -n 20 /var/log/apache2/grupo3_error.log
~~~

Una petición al sitio del Grupo 3 aparecería en su registro específico, porque el virtual host define `CustomLog`. Los logs deben rotarse para controlar su tamaño y manejarse con cuidado porque pueden incluir direcciones IP y datos de las solicitudes.

Fuente: [Apache, archivos de registro](https://httpd.apache.org/docs/2.4/logs.html).

## 7. DNS: qué problema resuelve y cómo se organiza

DNS permite consultar información asociada a nombres de dominio, incluyendo las direcciones necesarias para acceder a un servicio. Evita depender de una lista manual de IP y permite cambiar la infraestructura conservando el nombre que utiliza el usuario.

DNS no entrega la página HTML. Una respuesta DNS correcta tampoco garantiza que el servidor web esté encendido.

La jerarquía se interpreta desde la derecha. Para `www.ejemplo.com.`:

~~~text
.                  raíz
└── com            dominio de nivel superior (TLD)
    └── ejemplo    dominio registrado
        └── www    nombre dentro del dominio
~~~

La autoridad se distribuye mediante delegaciones entre zonas. Un dominio y una zona no siempre abarcan exactamente lo mismo: una parte del dominio puede delegarse a otros servidores.

Las respuestas pueden guardarse en caché durante el tiempo permitido por su TTL. Esto reduce consultas y explica por qué un cambio DNS puede no observarse inmediatamente en todos los clientes.

Fuente: [IETF, conceptos y funcionamiento del DNS](https://www.rfc-editor.org/rfc/rfc1034.html).

## 8. Tipos de servidores DNS

| Tipo o función | Qué hace |
|---|---|
| Raíz | Sirve la zona raíz y permite localizar servidores de los TLD; no contiene directamente la dirección de todas las páginas |
| TLD | Sirve una zona de nivel superior, como `.com`, y permite localizar las delegaciones de dominios registrados |
| Autoritativo | Responde con los datos de las zonas de las que es responsable |
| Recursivo | Resuelve consultas para el cliente, contactando otros servidores cuando hace falta y utilizando caché |

Estos conceptos no son cuatro categorías completamente excluyentes: los servidores raíz y de TLD también son autoritativos de sus respectivas zonas. Un servidor autoritativo de un dominio no tiene que ofrecer recursión a cualquier usuario.

Cuando no existen respuestas pertinentes en caché, un recursivo puede consultar la raíz, seguir la referencia al TLD y consultar después al autoritativo del dominio. No toda consulta recorre siempre todos esos pasos.

La infraestructura raíz se identifica mediante 13 autoridades con nombre, pero se distribuye en numerosas instancias físicas; no equivale a solo 13 máquinas.

Fuentes: [IETF, resolución y servidores DNS](https://www.rfc-editor.org/rfc/rfc1034.html) e [IANA, servidores raíz](https://www.iana.org/domains/root/servers).

## 9. Registros DNS: A, AAAA, CNAME, MX, NS y PTR

| Registro | Función | Ejemplo ilustrativo |
|---|---|---|
| A | Relaciona un nombre con una dirección IPv4 | `web.grupo3.test. A 192.168.56.10` |
| AAAA | Relaciona un nombre con una dirección IPv6 | `web.grupo3.test. AAAA 2001:db8::10` |
| CNAME | Declara un alias de otro nombre | `www.grupo3.test. CNAME web.grupo3.test.` |
| MX | Indica el servidor de correo de un dominio y su prioridad | `grupo3.test. MX 10 correo.grupo3.test.` |
| NS | Identifica servidores autoritativos de una zona o de una delegación | `grupo3.test. NS ns1.grupo3.test.` |
| PTR | Asocia una dirección, dentro de una zona inversa, con un nombre | `10.56.168.192.in-addr.arpa. PTR web.grupo3.test.` |

El destino de MX es un nombre, no una IP escrita directamente. Una prioridad MX numéricamente menor se prefiere frente a una mayor. Un CNAME es un alias, no una redirección HTTP, y normalmente no comparte su nombre con otros tipos de datos.

El registro AAAA del cuadro utiliza una dirección de documentación. Solo debe publicarse una dirección IPv6 en un entorno real cuando exista conectividad apropiada. No se añade un AAAA ficticio a la zona funcional propuesta.

SOA, aunque no aparece entre los seis registros pedidos, también es necesario para describir la autoridad y los parámetros de una zona.

Fuentes: [RFC 1035, tipos de registros](https://www.rfc-editor.org/rfc/rfc1035.html), [RFC 3596, registros AAAA](https://www.rfc-editor.org/rfc/rfc3596.html) y [BIND9, archivos de zona](https://bind9.readthedocs.io/en/stable/chapter3.html).

## 10. BIND9, zona directa y zona inversa

BIND9 es una implementación de servicios DNS. Su proceso de servidor se llama `named`. En Ubuntu los archivos de configuración se organizan habitualmente bajo `/etc/bind/`:

- `named.conf`: archivo que incluye las configuraciones correspondientes.
- `named.conf.options`: opciones globales de funcionamiento.
- `named.conf.local`: declaraciones de zonas del administrador.
- Archivos de zona: datos de los nombres y registros definidos.

Una zona directa permite consultar nombres para obtener direcciones u otros registros. Una zona inversa contiene registros PTR para consultar nombres a partir de direcciones. **Crear un A no crea automáticamente su PTR.**

El siguiente ejemplo es autoritativo para el laboratorio. Se desactiva la recursión, por lo que este servidor no se plantea como resolvedor general de Internet.

### 10.1. Instalar los paquetes

~~~bash
sudo apt update
sudo apt install bind9 bind9-utils dnsutils
~~~

`bind9` instala el servidor; `bind9-utils` proporciona herramientas administrativas y `dnsutils` permite disponer de utilidades de consulta como `dig` y `nslookup`.

### 10.2. Opciones del laboratorio

Adaptar el bloque `options` existente en `/etc/bind/named.conf.options`; no añadir dos bloques globales duplicados:

~~~bind
options {
    directory "/var/cache/bind";

    listen-on { 127.0.0.1; 192.168.56.10; };
    listen-on-v6 { none; };

    recursion no;
    allow-query { localhost; 192.168.56.0/24; };
    allow-transfer { none; };
};
~~~

Las direcciones y la subred deben corresponder al entorno real. Estas reglas limitan las consultas al equipo y a la red de laboratorio; las transferencias de zona no quedan abiertas.

### 10.3. Declarar las dos zonas

Añadir en `/etc/bind/named.conf.local`, conservando cualquier configuración que ya exista:

~~~bind
zone "grupo3.test" {
    type primary;
    file "/etc/bind/db.grupo3.test";
};

zone "56.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/db.192.168.56";
};
~~~

La zona inversa representa la red IPv4 192.168.56.0/24 con sus octetos invertidos.

### 10.4. Zona directa

Contenido propuesto de `/etc/bind/db.grupo3.test`:

~~~dns
$TTL 3600
$ORIGIN grupo3.test.

@ IN SOA ns1.grupo3.test. hostmaster.grupo3.test. (
    2026120701 ; serial
    3600       ; refresh
    900        ; retry
    604800     ; expire
    3600       ; negative cache TTL
)

@           IN NS    ns1.grupo3.test.
@           IN A     192.168.56.10
ns1         IN A     192.168.56.10
web         IN A     192.168.56.10
www         IN CNAME web.grupo3.test.
biblioteca  IN A     192.168.56.10
correo      IN A     192.168.56.20
@           IN MX 10 correo.grupo3.test.
~~~

Los puntos finales indican nombres absolutos. `@` representa el origen de la zona. El serial identifica la versión de los datos y debe incrementarse al cambiarlos, especialmente cuando existen servidores secundarios.

El registro MX se incluye para estudiar el tipo de dato; **no instala un servidor de correo**. Tampoco se afirma que el equipo 192.168.56.20 exista en la red del estudiante.

### 10.5. Zona inversa

Contenido propuesto de `/etc/bind/db.192.168.56`:

~~~dns
$TTL 3600
$ORIGIN 56.168.192.in-addr.arpa.

@ IN SOA ns1.grupo3.test. hostmaster.grupo3.test. (
    2026120701
    3600
    900
    604800
    3600
)

@   IN NS  ns1.grupo3.test.
10  IN PTR web.grupo3.test.
20  IN PTR correo.grupo3.test.
~~~

El propietario `10` completa el nombre `10.56.168.192.in-addr.arpa.`, correspondiente a 192.168.56.10. La resolución inversa pública se administra mediante la delegación de la red del proveedor; no se obtiene control de ella solo por registrar un dominio.

### 10.6. Validar antes de recargar

~~~bash
sudo named-checkconf /etc/bind/named.conf
sudo named-checkzone grupo3.test /etc/bind/db.grupo3.test
sudo named-checkzone 56.168.192.in-addr.arpa /etc/bind/db.192.168.56
sudo named-checkconf -z /etc/bind/named.conf
sudo systemctl restart bind9
systemctl status bind9 --no-pager
~~~

`named-checkconf` comprueba sintaxis e inclusiones; no demuestra por sí solo que el cliente pueda consultar. `named-checkzone` revisa la sintaxis e integridad de cada zona, y `named-checkconf -z` intenta cargar las zonas primarias. Se debe reiniciar únicamente cuando las validaciones terminan correctamente.

En Ubuntu el servicio puede identificarse como `named.service`, con `bind9.service` como alias según el paquete. Para investigar fallos se revisa la unidad que exista y su diario de systemd.

Fuentes: [Ubuntu, instalación y organización del DNS](https://ubuntu.com/server/docs/how-to/networking/install-dns/), [BIND9, configuración y zonas](https://bind9.readthedocs.io/en/stable/chapter3.html), [referencia de configuración](https://bind9.readthedocs.io/en/stable/reference.html) y [manuales de herramientas](https://bind9.readthedocs.io/en/stable/manpages.html).

## 11. Consultas y pruebas propuestas

Desde un cliente con acceso a la red del ejemplo:

~~~bash
dig @192.168.56.10 www.grupo3.test A
dig @192.168.56.10 grupo3.test MX
dig @192.168.56.10 grupo3.test NS
dig @192.168.56.10 -x 192.168.56.10
nslookup www.grupo3.test 192.168.56.10
~~~

En `dig`, `@192.168.56.10` elige el DNS al que se consulta. La consulta del alias `www` puede incluir su CNAME y la dirección del nombre de destino. `-x` solicita resolución inversa.

Resultados que deberían comprobarse **al ejecutar el laboratorio**, no salidas obtenidas en este informe:

| Prueba | Comportamiento esperado |
|---|---|
| Consulta A de www | Alias hacia web y dirección 192.168.56.10, según la respuesta solicitada |
| Consulta MX | Nombre correo.grupo3.test y prioridad 10 |
| Consulta NS | Nombre ns1.grupo3.test |
| Consulta inversa de 192.168.56.10 | PTR hacia web.grupo3.test |
| Consulta de un nombre inexistente de la zona | Respuesta negativa, normalmente NXDOMAIN |
| Petición web con el nombre correcto | Contenido del virtual host del Grupo 3 |

Para que el navegador resuelva `grupo3.test`, el cliente debe utilizar el DNS del laboratorio para ese dominio. Una consulta con `dig @...` no cambia automáticamente la configuración DNS del sistema. Si se utiliza este servidor autoritativo como único DNS general, las consultas ajenas a sus zonas no dispondrán de resolución recursiva.

Después de configurar la resolución del cliente:

~~~bash
curl http://www.grupo3.test/
~~~

Este acceso sí depende de la resolución de nombres del cliente. DNS necesita permitir tráfico UDP y TCP en el puerto 53; el sitio HTTP del ejemplo utiliza TCP 80. La conectividad y las reglas de firewall deben corresponder al laboratorio.

Para estudiar la delegación pública, una consulta diferente sería `dig +trace www.example.com`. No se debe esperar una delegación pública del dominio local `grupo3.test`.

Fuente: [ISC, manuales de dig, nslookup y BIND9](https://bind9.readthedocs.io/en/stable/manpages.html).

## 12. Cómo trabajan juntos DNS y el servidor web

La siguiente secuencia representa un acceso a `https://www.ejemplo.com/` sin respuestas DNS pertinentes en caché, con una resolución simplificada sin alias intermedios. Es un esquema explicativo, no una captura de tráfico:

~~~mermaid
sequenceDiagram
    actor Usuario
    participant Navegador
    participant Resolver as DNS recursivo
    participant Raiz as DNS raiz
    participant TLD as DNS del TLD com
    participant Autoridad as DNS autoritativo
    participant Web as Servidor web
    Usuario->>Navegador: Escribe https://www.ejemplo.com/
    Navegador->>Resolver: Consulta de direccion
    Resolver->>Raiz: Busca la delegacion de com
    Raiz-->>Resolver: Referencia a servidores del TLD
    Resolver->>TLD: Busca la delegacion de ejemplo.com
    TLD-->>Resolver: Referencia al DNS autoritativo
    Resolver->>Autoridad: Consulta www.ejemplo.com
    Autoridad-->>Resolver: Respuesta de direccion
    Resolver-->>Navegador: Direccion y tiempo de cache
    Navegador->>Web: Establece TLS por el puerto HTTPS
    Web-->>Navegador: Certificado y negociacion TLS
    Navegador->>Web: Solicitud HTTP protegida
    Web-->>Navegador: Respuesta y contenido
    Navegador-->>Usuario: Interpreta y muestra la pagina
~~~

En una visita real pueden utilizarse cachés del sistema o del navegador, consultas IPv4 e IPv6, conexiones ya existentes y solicitudes adicionales. No se recorre siempre la jerarquía completa.

En el laboratorio `grupo3.test`, el cliente consulta al BIND9 configurado para esa zona; no busca ese dominio local a través de la raíz pública.

## 13. Comandos y archivos solicitados: explicación individual

| Comando o ruta | Qué hace o qué contiene |
|---|---|
| `sudo apt install apache2` | Instala el servidor Apache y las dependencias necesarias |
| `/var/www/html` | DocumentRoot predeterminado habitual del sitio de Apache en Ubuntu; puede cambiarse |
| `/etc/apache2/sites-available/` | Guarda las definiciones disponibles de sitios virtuales |
| `sudo a2ensite grupo3.conf` | Habilita un sitio ya definido; crea su referencia en sites-enabled |
| `sudo systemctl reload apache2` | Solicita la recarga de la configuración del servicio; debe validarse antes |
| `/var/log/apache2/access.log` | Archivo de accesos predeterminado; un sitio puede tener su propio CustomLog |
| `sudo apt install bind9` | Instala el servidor DNS BIND9 |
| `/etc/bind/named.conf.local` | Declara las zonas DNS propias en la organización de archivos de Ubuntu |
| `sudo named-checkconf /etc/bind/named.conf` | Comprueba la sintaxis de la configuración y los archivos incluidos |
| `dig @192.168.56.10 www.grupo3.test A` | Consulta registros A de ese nombre al servidor DNS indicado |
| `nslookup www.grupo3.test 192.168.56.10` | Consulta la resolución del nombre utilizando el DNS especificado |

Esta tabla cubre todos los comandos y rutas indicados en la consigna. Los nombres de archivo y direcciones concretos corresponden únicamente al ejemplo del informe.

## 14. Diagnóstico básico

| Síntoma | Primera comprobación |
|---|---|
| El nombre no resuelve | DNS configurado en el cliente, consultas dig, registros y alcance de la zona |
| NXDOMAIN | Si el nombre consultado existe dentro de la zona pertinente |
| SERVFAIL | Estado del DNS, errores de configuración y, cuando corresponda, validación DNSSEC |
| La IP responde pero aparece otro sitio | ServerName, ServerAlias, sitio habilitado y nombre de host enviado |
| HTTP 404 | Ruta solicitada y contenido del DocumentRoot |
| HTTP 403 | Permisos y reglas de autorización del servidor |
| Advertencia de certificado | Nombre, vigencia y confianza del certificado |
| Conexión rechazada o agotada | Servicio escuchando, IP, puerto, ruta de red y firewall |

No se debe confundir un error DNS con un error HTTP: para recibir una respuesta HTTP de un servidor normalmente ya se consiguió establecer la conexión pertinente.

## 15. Aporte personal y conclusiones

Considero que la distinción principal es entre **encontrar un servicio** y **utilizarlo**. DNS permite localizarlo por nombre; Apache o Nginx atienden la solicitud web. Por eso un dominio puede resolver correctamente mientras su página falla, o una página puede funcionar por IP sin que su nombre esté configurado.

La publicación requiere coordinar contenido, permisos, sitio virtual, resolución de nombres y acceso de red. Para HTTPS se añaden el certificado y la configuración TLS. Los logs y las consultas DNS permiten comprobar por separado cada parte y localizar mejor los fallos.

Finalmente, una zona directa y una inversa cumplen funciones distintas. Documentar direcciones, rutas, nombres y resultados esperados evita asumir que instalar los paquetes basta para que todo el recorrido funcione.

## 16. Referencias

1. Canonical. [Instalación de Apache2 en Ubuntu Server](https://ubuntu.com/server/docs/how-to/web-services/install-apache2/).
2. Canonical. [Configuración de Apache2 y DocumentRoot](https://ubuntu.com/server/docs/how-to/web-services/configure-apache2-settings/).
3. Apache Software Foundation. [Módulos de multiprocesamiento](https://httpd.apache.org/docs/2.4/mpm.html).
4. Apache Software Foundation. [Sitios virtuales basados en nombres](https://httpd.apache.org/docs/2.4/vhosts/name-based.html).
5. Apache Software Foundation. [Archivos de registro](https://httpd.apache.org/docs/2.4/logs.html).
6. Nginx. [Guía de inicio](https://nginx.org/en/docs/beginners_guide.html).
7. Nginx. [Procesamiento de solicitudes y selección de servidor](https://nginx.org/en/docs/http/request_processing.html).
8. Canonical. [Instalación y configuración de DNS](https://ubuntu.com/server/docs/how-to/networking/install-dns/).
9. Internet Systems Consortium. [BIND9: configuraciones y archivos de zona](https://bind9.readthedocs.io/en/stable/chapter3.html).
10. Internet Systems Consortium. [Referencia de configuración de BIND9](https://bind9.readthedocs.io/en/stable/reference.html).
11. Internet Systems Consortium. [Manuales de dig, nslookup, named-checkconf y named-checkzone](https://bind9.readthedocs.io/en/stable/manpages.html).
12. IETF. [RFC 9110: semántica de HTTP](https://www.rfc-editor.org/rfc/rfc9110.html).
13. IETF. [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html).
14. IETF. [RFC 1034: conceptos y funcionamiento del DNS](https://www.rfc-editor.org/rfc/rfc1034.html).
15. IETF. [RFC 1035: implementación, tipos de registros y protocolo DNS](https://www.rfc-editor.org/rfc/rfc1035.html).
16. IETF. [RFC 3596: soporte de IPv6 y registros AAAA](https://www.rfc-editor.org/rfc/rfc3596.html).
17. IANA. [Servidores raíz](https://www.iana.org/domains/root/servers).
18. IETF. [RFC 2606: nombres reservados para pruebas](https://www.rfc-editor.org/rfc/rfc2606.html).
19. Let's Encrypt. [Funcionamiento de ACME y validación de dominios](https://letsencrypt.org/how-it-works/).

**Fecha de consulta de las fuentes:** 7 de diciembre de 2026.
