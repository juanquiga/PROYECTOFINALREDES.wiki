
10. Retos y Soluciones
Durante el desarrollo del proyecto el equipo DTJ enfrentó diversos retos técnicos que requirieron investigación, análisis y creatividad para ser resueltos. A continuación se documentan los principales retos encontrados y cómo fueron solucionados.

Reto 1 — Conectividad entre VMs en diferentes equipos físicos
Descripción del problema:
Las VMs estaban distribuidas en tres equipos físicos diferentes (Carva, Tifa y Quitian). Inicialmente las VMs estaban configuradas con redes internas de VirtualBox (LAN-QCC, SRV-QCC, DMZ-QCC), lo que impedía la comunicación entre VMs de diferentes equipos físicos. Al hacer ping desde pfSense hacia el Windows Server, el resultado era 100% de paquetes perdidos.
Capa TCP/IP afectada: Red (L3)
Análisis de causa raíz:
Las redes internas de VirtualBox son redes virtuales que solo existen dentro del mismo equipo físico. Una VM en el PC de Tifa no puede ver una VM en el PC de Carva si ambas están en redes internas diferentes.
Solución implementada:
Se cambió el modo de red de todas las VMs de Red Interna a Adaptador Puente (Bridged), conectando todas las VMs directamente al mismo WiFi físico. Esto permitió que todas las VMs obtuvieran IPs del mismo rango (192.168.1.x) y pudieran comunicarse entre sí como si fueran dispositivos físicos en la misma red.
Lección aprendida:
El modo Bridged es la opción correcta cuando se necesita comunicación entre VMs de diferentes equipos físicos. El modo Red Interna es apropiado cuando todas las VMs están en el mismo equipo físico.

Reto 2 — Red WiFi universitaria bloqueando comunicación entre dispositivos
Descripción del problema:
Al intentar conectar los equipos en la universidad, la red WiFi institucional bloqueaba la comunicación entre dispositivos de diferentes usuarios. Los pings entre PCs fallaban aunque estuvieran conectados al mismo WiFi.
Capa TCP/IP afectada: Red (L3)
Análisis de causa raíz:
Las redes WiFi universitarias e institucionales típicamente implementan client isolation (aislamiento de clientes), una medida de seguridad que impide que los dispositivos conectados al mismo punto de acceso se comuniquen entre sí. Esto protege a los usuarios de ataques entre pares pero impide la comunicación necesaria para el proyecto.
Solución implementada:
Se utilizó un hotspot personal desde un celular como punto de acceso WiFi privado. Al ser una red controlada por el equipo, no tenía restricciones de aislamiento y permitió comunicación completa entre todos los dispositivos.
Lección aprendida:
Para proyectos de redes que requieren comunicación entre múltiples dispositivos, es preferible usar una red privada controlada (hotspot) en lugar de redes institucionales o públicas.

Reto 3 — Acceso al webConfigurador de pfSense
Descripción del problema:
Después de realizar un reset de fábrica en pfSense para recuperarse de una configuración incorrecta, el webConfigurador dejó de ser accesible desde el navegador. pfSense por defecto solo permite acceso al webConfigurador desde la interfaz LAN, y después del reset la LAN tenía una IP diferente.
Capa TCP/IP afectada: Aplicación (L7)
Análisis de causa raíz:
pfSense implementa una regla de seguridad que bloquea el acceso al webConfigurador desde la interfaz WAN para prevenir administración remota no autorizada desde Internet. Al hacer el reset, las interfaces perdieron su configuración y el webConfigurador no era accesible desde ninguna interfaz.
Solución implementada:
Se accedió a la consola de pfSense directamente desde la VM y se usó la opción 2 (Set interface IP address) para configurar una IP de la LAN en el rango del WiFi (192.168.1.200). Esto permitió acceder al webConfigurador desde cualquier PC en la misma red.
Lección aprendida:
Siempre documentar las credenciales y configuraciones de pfSense. Ante problemas de acceso al webConfigurador, la consola local siempre está disponible como alternativa de administración.

Reto 4 — Reset accidental de pfSense
Descripción del problema:
Durante la configuración de reglas de firewall, se agregó una regla que bloqueó el acceso al webConfigurador de pfSense. La interfaz web dejó de responder y no se podía revertir el cambio.
Capa TCP/IP afectada: Transporte (L4) y Aplicación (L7)
Análisis de causa raíz:
Una regla de bloqueo mal configurada en la interfaz LAN interfirió con el tráfico hacia el webConfigurador de pfSense. Las reglas de firewall se aplicaron antes de que se pudiera verificar su correctitud.
Solución implementada:
Se utilizó la opción 15 (Restore recent configuration) desde la consola de pfSense para restaurar una configuración anterior funcional. pfSense mantiene un historial de configuraciones que permite revertir cambios fácilmente.
Lección aprendida:
Antes de aplicar reglas de firewall, verificar que no afecten el acceso de administración. pfSense incluye una Anti-Lockout Rule predeterminada que protege el acceso al webConfigurador, pero puede ser deshabilitada accidentalmente.

Reto 5 — Instalación de paquetes Squid y SquidGuard
Descripción del problema:
Al intentar instalar Squid y SquidGuard desde el Package Manager del webConfigurador de pfSense, la instalación fallaba repetidamente con errores de descarga y checksum incorrecto.
Capa TCP/IP afectada: Aplicación (L7)
Análisis de causa raíz:
Los servidores de paquetes de Netgate estaban experimentando problemas de conectividad o los paquetes estaban temporalmente no disponibles. El Package Manager del webConfigurador no tenía capacidad de reintento automático.
Solución implementada:
Se instalaron los paquetes directamente desde la consola de pfSense usando el gestor de paquetes del sistema operativo FreeBSD:
bashpkg install pfSense-pkg-squid
pkg install pfSense-pkg-squidGuard
Este método evita los problemas del Package Manager web y descarga los paquetes directamente desde los repositorios de FreeBSD.
Lección aprendida:
Cuando la interfaz web falla para tareas de administración, la consola del sistema siempre es una alternativa válida. Es importante conocer los comandos del sistema operativo subyacente (en este caso FreeBSD) para situaciones de emergencia.

Reto 6 — Listas negras de SquidGuard descontinuadas
Descripción del problema:
Las listas negras gratuitas de dominios para SquidGuard (shallalist.de, urlblacklist.com) habían sido discontinuadas o estaban inaccesibles, por lo que la descarga de categorías de filtrado fallaba.
Capa TCP/IP afectada: Aplicación (L7)
Análisis de causa raíz:
Muchos proyectos de listas negras gratuitas para proxies web han sido discontinuados en los últimos años por falta de mantenimiento o problemas legales. Las URLs referenciadas en la documentación oficial de pfSense ya no estaban disponibles.
Solución implementada:
Se obtuvo una lista negra funcional desde un repositorio alternativo. Adicionalmente se creó manualmente una categoría adult con dominios específicos para demostrar el funcionamiento del filtrado durante la sustentación.
Lección aprendida:
Las soluciones de filtrado de contenido requieren mantenimiento continuo de las listas negras. En producción se utilizaría un servicio comercial de reputación web como Cisco Talos o Symantec WebPulse que mantienen listas actualizadas automáticamente.

Reto 7 — Unión de clientes al dominio desde diferentes equipos físicos
Descripción del problema:
Al intentar unir el CLI-W01 de Tifa al dominio surconnect.dtj.net desde el PC de Tifa, aparecía el error "No se puede poner en contacto con un controlador de dominio de Active Directory en el dominio surconnect.dtj.net", aunque el nombre del dominio era correcto.
Capa TCP/IP afectada: Aplicación (L7) — DNS y Kerberos
Análisis de causa raíz:
El equipo cliente no podía resolver el nombre del dominio porque el DNS no estaba apuntando al Windows Server. Sin resolución DNS del dominio, Windows no puede localizar el controlador de dominio para autenticarse.
Solución implementada:
Se configuró el DNS del cliente Windows apuntando explícitamente al Windows Server (192.168.1.100) en la configuración de red. Una vez que el cliente podía resolver surconnect.dtj.net, la unión al dominio fue exitosa.
Lección aprendida:
La resolución DNS es fundamental para el funcionamiento de Active Directory. Antes de unir un equipo al dominio, siempre verificar que el DNS del cliente apunte al controlador de dominio usando nslookup surconnect.dtj.net.