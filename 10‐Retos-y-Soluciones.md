10. Retos y Soluciones

Durante el desarrollo del proyecto, el equipo DTJ enfrentó diversos retos técnicos que requirieron investigación, análisis y creatividad para ser resueltos. A continuación se documentan los principales problemas encontrados y las soluciones implementadas.

------------------------------------------------------------

Reto 1 — Conectividad entre VMs en Diferentes Equipos Físicos

Descripción del Problema

Las máquinas virtuales estaban distribuidas en tres equipos físicos diferentes (Carva, Tifa y Quitian). Inicialmente, las VMs fueron configuradas utilizando redes internas de VirtualBox (LAN-QCC, SRV-QCC y DMZ-QCC), lo que impedía la comunicación entre VMs ubicadas en diferentes computadores físicos.

Al realizar pruebas de conectividad, los pings entre pfSense y el Windows Server presentaban 100% de pérdida de paquetes.

------------------------------------------------------------

Capa TCP/IP Afectada

Red (L3)

------------------------------------------------------------

Análisis de Causa Raíz

Las redes internas de VirtualBox únicamente existen dentro del mismo equipo físico. Una VM ubicada en el computador de Tifa no puede comunicarse con una VM ubicada en el computador de Carva si ambas están conectadas a redes internas independientes.

------------------------------------------------------------

Solución Implementada

Se cambió el modo de red de todas las VMs desde “Red Interna” hacia “Adaptador Puente” (Bridged Adapter).

Esto permitió que todas las VMs se conectaran directamente a la misma red WiFi física y obtuvieran direcciones IP dentro del rango 192.168.1.x.

Como resultado, todas las máquinas virtuales pudieron comunicarse entre sí como dispositivos reales dentro de una misma LAN.

------------------------------------------------------------

Lección Aprendida

El modo Bridged es la opción adecuada cuando se requiere comunicación entre VMs distribuidas en diferentes equipos físicos.

El modo Red Interna únicamente es apropiado cuando todas las VMs están alojadas en el mismo computador.

------------------------------------------------------------

Reto 2 — Red WiFi Universitaria Bloqueando Comunicación

Descripción del Problema

Al intentar integrar todos los equipos utilizando la red WiFi institucional de la universidad, los dispositivos no podían comunicarse entre sí aunque estuvieran conectados al mismo punto de acceso.

Los pings entre equipos fallaban constantemente.

------------------------------------------------------------

Capa TCP/IP Afectada

Red (L3)

------------------------------------------------------------

Análisis de Causa Raíz

Las redes institucionales suelen implementar mecanismos de seguridad como “Client Isolation” o aislamiento de clientes, que impiden la comunicación directa entre dispositivos conectados al mismo WiFi.

Esta medida protege a los usuarios frente a ataques internos, pero bloquea la comunicación necesaria para laboratorios de redes.

------------------------------------------------------------

Solución Implementada

Se utilizó un hotspot personal desde un teléfono celular como punto de acceso WiFi privado.

Al tratarse de una red controlada por el equipo, no existían restricciones de aislamiento y todos los dispositivos pudieron comunicarse correctamente.

------------------------------------------------------------

Lección Aprendida

Para proyectos de redes y virtualización es recomendable utilizar redes privadas controladas en lugar de redes públicas o institucionales.

------------------------------------------------------------

Reto 3 — Acceso al webConfigurador de pfSense

Descripción del Problema

Después de realizar un reset de fábrica en pfSense para corregir una configuración incorrecta, el webConfigurador dejó de ser accesible desde el navegador.

pfSense únicamente permite acceso administrativo desde la interfaz LAN y, después del reset, la LAN había perdido su configuración original.

------------------------------------------------------------

Capa TCP/IP Afectada

Aplicación (L7)

------------------------------------------------------------

Análisis de Causa Raíz

pfSense implementa una política de seguridad que bloquea el acceso administrativo desde la interfaz WAN para evitar administración remota no autorizada.

Tras el reset, las interfaces perdieron la configuración IP y el webConfigurador quedó inaccesible.

------------------------------------------------------------

Solución Implementada

Se accedió directamente a la consola de pfSense desde la máquina virtual y se utilizó la opción:

2 — Set interface IP address

Se configuró manualmente la interfaz LAN con una IP del rango del WiFi:

192.168.1.200

Esto permitió recuperar el acceso al webConfigurador desde cualquier equipo conectado a la red.

------------------------------------------------------------

Lección Aprendida

La consola local de pfSense siempre está disponible como mecanismo de recuperación ante fallos del webConfigurador.

Es fundamental documentar direcciones IP, credenciales y configuraciones críticas.

------------------------------------------------------------

Reto 4 — Bloqueo Accidental del webConfigurador de pfSense

Descripción del Problema

Durante la creación de reglas de firewall, se configuró accidentalmente una regla que bloqueó el acceso al webConfigurador.

La interfaz web dejó de responder y no era posible revertir el cambio desde el navegador.

------------------------------------------------------------

Capas TCP/IP Afectadas

- Transporte (L4)
- Aplicación (L7)

------------------------------------------------------------

Análisis de Causa Raíz

La regla de firewall aplicada en la interfaz LAN interfirió con el tráfico HTTPS hacia el webConfigurador de pfSense.

Las reglas fueron aplicadas antes de validar completamente su funcionamiento.

------------------------------------------------------------

Solución Implementada

Desde la consola local de pfSense se utilizó la opción:

15 — Restore recent configuration

pfSense restauró automáticamente una configuración funcional previamente guardada.

------------------------------------------------------------

Lección Aprendida

Antes de aplicar reglas de firewall es necesario validar que no afecten el acceso administrativo.

La regla Anti-Lockout de pfSense protege el acceso al webConfigurador, pero puede deshabilitarse accidentalmente.

------------------------------------------------------------

Reto 5 — Instalación de Squid y SquidGuard

Descripción del Problema

La instalación de Squid y SquidGuard desde el Package Manager del webConfigurador fallaba constantemente mostrando errores de descarga y checksum.

------------------------------------------------------------

Capa TCP/IP Afectada

Aplicación (L7)

------------------------------------------------------------

Análisis de Causa Raíz

Los servidores de paquetes de Netgate presentaban problemas temporales de disponibilidad o conectividad.

El Package Manager web no gestionaba adecuadamente los reintentos de descarga.

------------------------------------------------------------

Solución Implementada

Los paquetes fueron instalados directamente desde la consola de pfSense utilizando comandos del sistema FreeBSD:

bash

pkg install pfSense-pkg-squid
pkg install pfSense-pkg-squidGuard

Esto permitió descargar e instalar los paquetes directamente desde los repositorios del sistema operativo.

------------------------------------------------------------

Lección Aprendida

Cuando la interfaz web presenta fallos administrativos, la consola del sistema operativo sigue siendo una alternativa confiable.

Es importante conocer comandos básicos del sistema subyacente (FreeBSD en pfSense).

------------------------------------------------------------

Reto 6 — Listas Negras de SquidGuard Descontinuadas

Descripción del Problema

Las listas negras gratuitas utilizadas tradicionalmente por SquidGuard (shallalist.de y urlblacklist.com) estaban descontinuadas o inaccesibles.

La descarga automática de categorías de filtrado fallaba.

------------------------------------------------------------

Capa TCP/IP Afectada

Aplicación (L7)

------------------------------------------------------------

Análisis de Causa Raíz

Muchos proyectos gratuitos de listas negras dejaron de mantenerse debido a problemas legales, económicos o de mantenimiento.

Las URLs documentadas oficialmente ya no funcionaban.

------------------------------------------------------------

Solución Implementada

Se obtuvo una lista negra funcional desde un repositorio alternativo.

Adicionalmente se creó manualmente una categoría “adult” con dominios específicos para demostrar el filtrado durante la sustentación.

------------------------------------------------------------

Lección Aprendida

Las soluciones de filtrado requieren mantenimiento constante y actualización periódica de listas de reputación.

En producción se recomienda utilizar servicios comerciales especializados.

------------------------------------------------------------

Reto 7 — Unión de Clientes al Dominio

Descripción del Problema

Al intentar unir el equipo CLI-W01 de Tifa al dominio surconnect.dtj.net aparecía el error:

“No se puede poner en contacto con un controlador de dominio de Active Directory”.

------------------------------------------------------------

Capa TCP/IP Afectada

Aplicación (L7) — DNS y Kerberos

------------------------------------------------------------

Análisis de Causa Raíz

El cliente Windows no podía resolver el dominio porque el DNS no estaba apuntando al controlador de dominio.

Sin resolución DNS funcional, Active Directory no puede localizar el servicio Kerberos ni los registros SRV del dominio.

------------------------------------------------------------

Solución Implementada

Se configuró manualmente el DNS del cliente Windows apuntando al servidor:

192.168.1.100

Después de esto, el dominio surconnect.dtj.net pudo resolverse correctamente y la unión al dominio fue exitosa.

------------------------------------------------------------

Lección Aprendida

DNS es un componente crítico para el funcionamiento de Active Directory.

Antes de unir un cliente al dominio siempre se debe validar la resolución DNS mediante:

nslookup surconnect.dtj.net