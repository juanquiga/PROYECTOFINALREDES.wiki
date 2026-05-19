<head></head><hr class="border-border-200 border-t-0.5 my-3 mx-1.5" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">5. Control de Acceso Perimetral y Filtrado</h3><h4 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">5.1 Dispositivo de control de acceso — pfSense</h4><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">pfSense CE 2.7.2 fue configurado como dispositivo de control de acceso perimetral, cumpliendo simultáneamente las funciones de firewall, router y controlador de tráfico entre zonas. Todas las comunicaciones entre zonas pasan obligatoriamente por pfSense, garantizando el principio de mínimo privilegio.</p><h4 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">5.2 Reglas de firewall implementadas</h4><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Las reglas fueron configuradas desde la interfaz web de pfSense (webConfigurador) accesible en<span class="Apple-converted-space"> </span><strong><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://172.16.0.1/">https://172.16.0.1</a></strong>. Se implementaron en la interfaz LAN las siguientes reglas:</p><h5 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Reglas en interfaz LAN</h5><div class="overflow-x-auto w-full px-2 mb-6" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">


</div>5. Control de Acceso Perimetral y Filtrado
5.1 Dispositivo de control de acceso — pfSense
pfSense CE 2.7.2 fue configurado como dispositivo de control de acceso perimetral, cumpliendo simultáneamente las funciones de firewall, router y controlador de tráfico entre zonas. Todas las comunicaciones entre zonas pasan obligatoriamente por pfSense, garantizando el principio de mínimo privilegio.
5.2 Reglas de firewall implementadas
Las reglas fueron configuradas desde la interfaz web de pfSense (webConfigurador) accesible en https://172.16.0.1/. Se implementaron en la interfaz LAN las siguientes reglas:
Reglas en interfaz LAN
#AcciónProtocoloOrigenDestinoPuertoDescripción1Pass*LAN AddressLAN Address443, 80Anti-Lockout Rule (regla predeterminada)2PassIPv4 *LAN subnets**Default allow LAN to any rule3PassIPv6 *LAN subnets**Default allow LAN IPv6 to any rule4PassTCPLAN subnets192.168.1.16HTTPS (443)Permitir acceso web DMZ5BlockTCPLAN subnetsAnyTelnet (23)Bloquear Telnet
Justificación de las reglas
Regla 4 — Permitir acceso web DMZ:
Permite que los equipos de la LAN accedan al servidor web corporativo en la DMZ únicamente a través del protocolo HTTPS (puerto 443), garantizando que el acceso al portal sea siempre cifrado. Esta regla responde directamente al requerimiento R7.
Regla 5 — Bloquear Telnet:
Bloquea el protocolo Telnet (puerto 23) desde la LAN, ya que es un protocolo inseguro que transmite credenciales en texto plano. Esta regla responde al requerimiento R2 que establece que la administración remota debe realizarse exclusivamente por protocolos seguros (SSH y RDP).
5.3 Control de acceso remoto (R2)
El requerimiento R2 establece que la administración de servidores debe realizarse exclusivamente mediante:

SSH (puerto 22) para servidores Linux
RDP (puerto 3389) para servidores Windows

Para cumplir este requerimiento se bloqueó Telnet (puerto 23) como protocolo inseguro de administración remota. En la sustentación se puede demostrar que el acceso SSH al servidor Ubuntu funciona correctamente desde la LAN.
5.4 Filtrado de contenido web (R3)
Para el filtrado de contenido web se instalaron los paquetes Squid y SquidGuard en pfSense.
5.4.1 Instalación de Squid
Squid fue instalado desde la consola de pfSense mediante el comando:
bashpkg install pfSense-pkg-squid
Configuración de Squid:

Proxy habilitado en interfaz LAN
Puerto de escucha: 3128
Modo: proxy transparente

5.4.2 Instalación de SquidGuard
SquidGuard fue instalado desde la consola de pfSense mediante el comando:
bashpkg install pfSense-pkg-squidGuard
SquidGuard es el complemento de Squid que permite el filtrado de contenido por categorías. Se configuró con una lista negra descargada desde un repositorio externo y se creó manualmente una categoría adult con los siguientes dominios bloqueados:
pornhub.com
xvideos.com
xhamster.com
Reto encontrado: Durante la configuración de SquidGuard se presentaron dificultades para descargar las listas negras desde repositorios públicos como shallalist.de y urlblacklist.com, ya que varios de estos servicios gratuitos han sido discontinuados. Se logró descargar una lista funcional desde un repositorio alternativo facilitado por un colaborador externo.
5.5 Restricción de administración remota
Para garantizar el cumplimiento del requerimiento R2, pfSense fue configurado para bloquear protocolos de administración remota no autorizados como Telnet. Los protocolos autorizados son:
ProtocoloPuertoUsoSSH22Administración remota de servidores Linux (Ubuntu)RDP3389Administración remota de servidores Windows (Windows Server)Telnet23BLOQUEADO — protocolo inseguro
5.6 Acceso al servidor web desde la LAN y desde Internet
Desde la LAN:
Los equipos clientes de la LAN pueden acceder al portal web corporativo mediante:

URL: https://dtj.net/
El DNS interno resuelve dtj.net → 192.168.1.16 (Ubuntu)
La conexión se establece sobre HTTPS con certificado autofirmado

Desde Internet:
En la implementación actual, el acceso desde Internet no está habilitado debido a las limitaciones del entorno virtualizado doméstico (red NAT del router). En un entorno de producción, se configuraría una regla de NAT en pfSense para redirigir el tráfico entrante en el puerto 443 hacia el servidor web de la DMZ.
5.7 Análisis por capa del modelo TCP/IP
RequerimientoCapa TCP/IPMecanismo implementadoSegmentación en zonasRed (L3)Subredes distintas con pfSense como router entre ellasBloqueo de TelnetTransporte (L4)Regla de firewall filtrando por puerto 23Acceso HTTPS al portalTransporte (L4)Regla permitiendo puerto 443 hacia DMZFiltrado de contenidoAplicación (L7)Squid + SquidGuard como proxy de aplicaciónAdministración SSH/RDPTransporte (L4)Control por puerto 22 y 3389