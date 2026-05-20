8. Servidor Web Corporativo (DMZ)

8.1 Justificación de la Ubicación en la DMZ

El servidor web fue ubicado en la zona DMZ (OPT2) por las siguientes razones de seguridad:

- La DMZ es la zona diseñada para alojar servicios que deben ser accesibles desde la LAN de forma controlada.
- Al estar separado de la zona de servidores internos, si el servidor web fuera comprometido, el atacante no tendría acceso directo a Active Directory ni al servidor de archivos.
- pfSense controla el tráfico entre la LAN y la DMZ, aplicando el principio de mínimo privilegio.
- Esta arquitectura responde directamente al requerimiento R7 del proyecto.

------------------------------------------------------------

8.2 Tecnología Seleccionada — Nginx

Se seleccionó Nginx como servidor web por las siguientes razones:

- Es un servidor web de alto rendimiento ampliamente utilizado en producción.
- Consume menos recursos que Apache bajo condiciones de alta concurrencia.
- Tiene una configuración más simple para HTTPS y certificados SSL.
- Se encontraba preinstalado y funcional en Ubuntu Server ARM64 del equipo de Quitian.
- Soporta redirección automática de HTTP a HTTPS de forma nativa.

------------------------------------------------------------

8.3 Configuración del Servidor Nginx

El servidor Nginx fue configurado para servir el portal corporativo mediante HTTPS.

Archivo principal de configuración:

/etc/nginx/sites-available/default

------------------------------------------------------------

Contenido del Archivo de Configuración

nginx

server {
    listen 80;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name dtj.net;

    ssl_certificate /etc/ssl/certs/surconnect.crt;
    ssl_certificate_key /etc/ssl/private/surconnect.key;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

------------------------------------------------------------

Descripción de la Configuración

- El primer bloque "server" escucha en el puerto 80 (HTTP) y redirige automáticamente todas las peticiones hacia HTTPS utilizando un código 301 (Moved Permanently).
- El segundo bloque "server" escucha en el puerto 443 (HTTPS) y sirve el contenido alojado en /var/www/html.
- La directiva ssl_certificate apunta al certificado autofirmado generado con OpenSSL.
- La directiva server_name está configurada como dtj.net para responder a las solicitudes del dominio corporativo.

------------------------------------------------------------

8.4 Certificado SSL Autofirmado

Se generó un certificado SSL autofirmado utilizando OpenSSL para habilitar HTTPS en el servidor web.

Comando utilizado:

bash

sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout /etc/ssl/private/surconnect.key \
-out /etc/ssl/certs/surconnect.crt

------------------------------------------------------------

Parámetros del Certificado

| Campo                  | Valor |
|-------------------------|-------|
| Country Name            | CO |
| State                   | Cundinamarca |
| Locality                | Bogota |
| Organization            | SurConnect IT Solutions |
| Organizational Unit     | DTJ |
| Common Name             | dtj.net |
| Validez                 | 365 días |
| Algoritmo               | RSA 2048 bits |

------------------------------------------------------------

Nota sobre el Certificado Autofirmado

En un entorno de producción se utilizaría un certificado emitido por una Autoridad Certificadora (CA) oficial como:

- Let's Encrypt
- DigiCert
- Sectigo

El certificado autofirmado genera una advertencia de seguridad en el navegador debido a que no está validado por una CA confiable, aunque sigue garantizando el cifrado del tráfico entre cliente y servidor.

------------------------------------------------------------

8.5 Portal Corporativo — Página Web

Se desarrolló una página web personalizada para el portal corporativo de SurConnect IT Solutions.

Ubicación:

/var/www/html/index.html

------------------------------------------------------------

Contenido del Portal

html

<title>SurConnect IT Solutions</title>

<style>
body {
    font-family: Arial, sans-serif;
    background-color: #0a1628;
    color: white;
    text-align: center;
    padding: 50px;
}

h1 {
    color: #00aaff;
    font-size: 48px;
}

h2 {
    color: #ffffff;
    font-size: 24px;
}

p {
    font-size: 18px;
    color: #cccccc;
}

.logo {
    font-size: 80px;
}
</style>

🌐

SurConnect IT Solutions
Portal Corporativo

Bienvenido al portal interno de SurConnect IT Solutions.

Servicios de outsourcing de TI | Ciberseguridad | Infraestructura

Colombia | Sudamérica

Equipo DTJ

------------------------------------------------------------

8.6 Configuración del DNS Interno

Para permitir el acceso al portal utilizando el nombre de dominio dtj.net en lugar de una dirección IP, se configuró el servicio DNS en Windows Server 2022.

------------------------------------------------------------

Zona DNS Creada

| Parámetro                  | Valor |
|-----------------------------|-------|
| Tipo de zona                | Primary Zone |
| Nombre de zona              | dtj.net |
| Actualizaciones dinámicas   | Allow only secure dynamic updates |

------------------------------------------------------------

Registros DNS Configurados

| Tipo | Nombre | IP | Descripción |
|------|---------|----|-------------|
| A | @ (dtj.net) | 192.168.1.16 | Registro raíz del dominio |
| A | www | 192.168.1.16 | Subdominio www |

------------------------------------------------------------

Verificación de Resolución DNS

C:\Users\Administrator> nslookup dtj.net

Servidor: Unknown
Address: 192.168.1.100

Nombre: dtj.net
Address: 192.168.1.16

------------------------------------------------------------

8.7 Validación del Acceso al Portal

Acceso desde la LAN

Desde el cliente Windows 10 (CLI-W01-Carva) con sesión iniciada como:

SURCONNECT\jempleado

Procedimiento realizado:

1. Abrir Microsoft Edge.
2. Ingresar:
   https://dtj.net/
3. El DNS interno resuelve:
   dtj.net → 192.168.1.16
4. Nginx entrega el portal corporativo mediante HTTPS.

Resultado:

✅ Portal de SurConnect IT Solutions accesible correctamente mediante HTTPS.

------------------------------------------------------------

Redirección HTTP a HTTPS

Al intentar acceder mediante HTTP:

http://dtj.net

Resultado:

http://dtj.net → 301 Redirect → https://dtj.net

✅ La redirección automática hacia HTTPS funciona correctamente.

------------------------------------------------------------

8.8 Comandos de Verificación en Ubuntu

bash

# Verificar estado de Nginx
sudo systemctl status nginx

# Verificar que Nginx escucha en puertos 80 y 443
sudo ss -tlnp | grep nginx

# Verificar certificado SSL
sudo openssl x509 -in /etc/ssl/certs/surconnect.crt -text -noout

# Probar acceso local al portal
curl -k https://localhost

------------------------------------------------------------

8.9 Análisis por Capa del Modelo TCP/IP

| Aspecto                         | Capa TCP/IP        | Descripción |
|----------------------------------|--------------------|-------------|
| Transporte HTTP/HTTPS            | Transporte (L4)    | TCP puertos 80 y 443 |
| Resolución de nombres            | Aplicación (L7)    | DNS interno resuelve dtj.net → IP |
| Cifrado del tráfico              | Aplicación (L7)    | TLS 1.2/1.3 con certificado RSA 2048 bits |
| Redirección HTTP → HTTPS         | Aplicación (L7)    | Nginx devuelve código HTTP 301 |
| Segmentación en DMZ              | Red (L3)           | pfSense separa DMZ de LAN y servidores internos |