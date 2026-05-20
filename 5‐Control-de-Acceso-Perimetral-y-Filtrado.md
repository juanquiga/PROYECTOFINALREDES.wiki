5. Control de Acceso Perimetral y Filtrado

5.1 Dispositivo de Control de Acceso — pfSense

pfSense CE 2.7.2 fue configurado como dispositivo de control de acceso perimetral, cumpliendo simultáneamente las funciones de:

- Firewall
- Router
- Controlador de tráfico entre zonas

Todas las comunicaciones entre zonas pasan obligatoriamente por pfSense, garantizando el cumplimiento del principio de mínimo privilegio.

------------------------------------------------------------

5.2 Reglas de Firewall Implementadas

Las reglas fueron configuradas desde la interfaz web de pfSense (webConfigurator), accesible mediante:

https://172.16.0.1/

Se implementaron las siguientes reglas en la interfaz LAN.

------------------------------------------------------------

Reglas en Interfaz LAN

| # | Acción | Protocolo | Origen         | Destino        | Puerto      | Descripción |
|---|---------|------------|----------------|----------------|-------------|-------------|
| 1 | Pass    | *          | LAN Address    | LAN Address    | 443, 80     | Anti-Lockout Rule (regla predeterminada) |
| 2 | Pass    | IPv4 *     | LAN subnets    | *              | *           | Default allow LAN to any rule |
| 3 | Pass    | IPv6 *     | LAN subnets    | *              | *           | Default allow LAN IPv6 to any rule |
| 4 | Pass    | TCP        | LAN subnets    | 192.168.1.16   | HTTPS (443) | Permitir acceso web DMZ |
| 5 | Block   | TCP        | LAN subnets    | Any            | Telnet (23) | Bloquear Telnet |

------------------------------------------------------------

Justificación de las Reglas

Regla 4 — Permitir acceso web DMZ

Permite que los equipos de la LAN accedan al servidor web corporativo ubicado en la DMZ únicamente mediante el protocolo HTTPS (puerto 443), garantizando que el acceso al portal sea cifrado y seguro.

Esta regla responde directamente al requerimiento R7 del proyecto.

------------------------------------------------------------

Regla 5 — Bloquear Telnet

Bloquea el protocolo Telnet (puerto 23) desde la LAN, debido a que este protocolo transmite credenciales en texto plano y representa un riesgo de seguridad.

Esta regla responde al requerimiento R2, el cual establece que la administración remota debe realizarse exclusivamente mediante protocolos seguros como SSH y RDP.

------------------------------------------------------------

5.3 Control de Acceso Remoto (R2)

El requerimiento R2 establece que la administración remota de servidores debe realizarse exclusivamente mediante:

- SSH (puerto 22) para servidores Linux
- RDP (puerto 3389) para servidores Windows

Para cumplir este requerimiento se bloqueó Telnet (puerto 23) como protocolo inseguro de administración remota.

Durante la sustentación se puede demostrar que el acceso SSH al servidor Ubuntu funciona correctamente desde la LAN.

------------------------------------------------------------

5.4 Filtrado de Contenido Web (R3)

Para implementar el filtrado de contenido web se instalaron los paquetes Squid y SquidGuard sobre pfSense.

------------------------------------------------------------

5.4.1 Instalación de Squid

Squid fue instalado desde la consola de pfSense mediante el siguiente comando:

bash
pkg install pfSense-pkg-squid

------------------------------------------------------------

Configuración de Squid

- Proxy habilitado en interfaz LAN
- Puerto de escucha: 3128
- Modo: Proxy Transparente

------------------------------------------------------------

5.4.2 Instalación de SquidGuard

SquidGuard fue instalado desde la consola de pfSense mediante el siguiente comando:

bash
pkg install pfSense-pkg-squidGuard

SquidGuard es el complemento encargado del filtrado de contenido por categorías.

Se configuró utilizando listas negras descargadas desde un repositorio externo y se creó manualmente una categoría denominada:

adult

Dominios bloqueados:

- pornhub.com
- xvideos.com
- xhamster.com

------------------------------------------------------------

Reto Encontrado Durante la Configuración

Durante la implementación de SquidGuard se presentaron dificultades para descargar listas negras desde repositorios públicos como:

- shallalist.de
- urlblacklist.com

Varios de estos servicios gratuitos se encuentran discontinuados actualmente.

Finalmente se logró obtener una lista funcional desde un repositorio alternativo facilitado por un colaborador externo.

------------------------------------------------------------

5.5 Restricción de Administración Remota

Para garantizar el cumplimiento del requerimiento R2, pfSense fue configurado para bloquear protocolos inseguros de administración remota como Telnet.

Los protocolos autorizados son:

| Protocolo | Puerto | Uso |
|-----------|---------|-----|
| SSH       | 22      | Administración remota de servidores Linux (Ubuntu) |
| RDP       | 3389    | Administración remota de servidores Windows (Windows Server) |
| Telnet    | 23      | BLOQUEADO — protocolo inseguro |

------------------------------------------------------------

5.6 Acceso al Servidor Web desde la LAN y desde Internet

Desde la LAN

Los equipos cliente de la LAN pueden acceder al portal web corporativo mediante:

URL:
https://dtj.net/

Características de acceso:

- El DNS interno resuelve:
  dtj.net → 192.168.1.16
- La conexión se establece mediante HTTPS.
- Se utiliza un certificado autofirmado.

------------------------------------------------------------

Desde Internet

En la implementación actual, el acceso desde Internet no se encuentra habilitado debido a las limitaciones del entorno virtualizado doméstico y la red NAT del router.

En un entorno de producción, se configuraría una regla NAT en pfSense para redirigir el tráfico entrante del puerto 443 hacia el servidor web ubicado en la DMZ.

------------------------------------------------------------

5.7 Análisis por Capa del Modelo TCP/IP

| Requerimiento                 | Capa TCP/IP      | Mecanismo Implementado |
|--------------------------------|------------------|-------------------------|
| Segmentación en zonas          | Red (L3)         | Subredes distintas con pfSense como router entre ellas |
| Bloqueo de Telnet              | Transporte (L4)  | Regla de firewall filtrando por puerto 23 |
| Acceso HTTPS al portal         | Transporte (L4)  | Regla permitiendo puerto 443 hacia la DMZ |
| Filtrado de contenido          | Aplicación (L7)  | Squid + SquidGuard como proxy de aplicación |
| Administración SSH/RDP         | Transporte (L4)  | Control mediante puertos 22 y 3389 |