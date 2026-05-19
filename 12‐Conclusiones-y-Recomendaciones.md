
12. Conclusiones y Recomendaciones
12.1 Conclusiones
Conclusión 1 — Segmentación de red como principio fundamental de seguridad
La implementación de zonas de seguridad diferenciadas (LAN, Servidores Internos, DMZ y WAN) demostró ser el fundamento sobre el cual se construye toda la seguridad perimetral de la red. Al separar los servidores internos de la DMZ y de la LAN mediante pfSense, se garantiza que una eventual vulnerabilidad en el servidor web no comprometa directamente el directorio de usuarios ni los archivos internos de la organización. Esta arquitectura refleja el principio de defensa en profundidad ampliamente adoptado en la industria.
Conclusión 2 — La autenticación centralizada simplifica la administración y refuerza la seguridad
La implementación de Active Directory con dominio surconnect.dtj.net demostró que la gestión centralizada de usuarios y políticas reduce significativamente los riesgos de seguridad asociados a credenciales inconsistentes. Con un único directorio, el administrador puede aplicar políticas de contraseña, bloqueo de cuentas y restricciones de acceso a todos los equipos del dominio simultáneamente, eliminando la necesidad de configurar cada equipo individualmente.
Conclusión 3 — Las políticas de grupo permiten control granular por rol
La configuración de GPOs diferenciadas por rol (GPO-Empleados y GPO-SoporteTecnico) demostró que es posible aplicar el principio de mínimo privilegio a nivel de usuario de forma eficiente. Un empleado normal no puede abrir el CMD ni instalar software, mientras que un técnico de soporte sí puede hacerlo. Esta diferenciación es crítica en entornos corporativos donde no todos los usuarios deben tener los mismos permisos sobre sus equipos.
Conclusión 4 — El DNS interno es clave para la experiencia del usuario
La configuración del servidor DNS interno para resolver el dominio dtj.net demostró que los usuarios no necesitan recordar IPs para acceder a los servicios corporativos. La resolución de nombres humaniza el acceso a los recursos de red y facilita futuras migraciones de servidores sin afectar a los usuarios, ya que solo se actualizaría el registro DNS.
Conclusión 5 — Los entornos virtualizados son una herramienta poderosa para la simulación de infraestructuras
El proyecto demostró que es posible simular una infraestructura de red empresarial compleja usando únicamente tres laptops personales y software gratuito (VirtualBox, UTM, pfSense CE, Ubuntu Server y Windows Server de evaluación). Esto valida que la virtualización es una herramienta accesible y poderosa tanto para el aprendizaje como para la experimentación en entornos controlados antes de implementar en producción.
Conclusión 6 — La distribución de VMs en múltiples equipos físicos introduce complejidad de red
Al distribuir las VMs en tres equipos físicos diferentes, el equipo enfrentó retos de conectividad que no existirían en un entorno de un solo equipo. La solución mediante modo Bridged y hotspot personal evidenció que la arquitectura de red del entorno físico subyacente tiene un impacto directo en el comportamiento de la red virtualizada. Este aprendizaje es directamente transferible a entornos de producción donde los servidores están distribuidos en diferentes racks o datacenters.

12.2 Recomendaciones
Recomendación 1 — Implementar un controlador de dominio secundario
Para garantizar alta disponibilidad del servicio de autenticación, se recomienda implementar un segundo Windows Server como controlador de dominio secundario con replicación automática del directorio. Esto eliminaría el punto único de falla (SPOF) identificado durante las pruebas, donde el apagado del Windows Server dejaba a los clientes sin capacidad de autenticación.
Recomendación 2 — Obtener certificado SSL de una CA oficial
El certificado autofirmado generado con OpenSSL cumple su función de cifrar el tráfico, pero genera advertencias de seguridad en los navegadores. Se recomienda obtener un certificado gratuito de Let's Encrypt para el dominio dtj.net en un entorno de producción. Esto eliminaría las advertencias y generaría mayor confianza en los usuarios.
Recomendación 3 — Implementar DHCP en pfSense
Actualmente las IPs de todos los dispositivos están configuradas manualmente. Se recomienda configurar el servicio DHCP en pfSense para la zona LAN, lo que facilitaría la incorporación de nuevos equipos sin necesidad de configuración manual de red. El servidor DHCP puede configurarse para respetar reservas de IP para servidores críticos.
Recomendación 4 — Implementar reglas de firewall más granulares
Las reglas de firewall actuales permiten todo el tráfico de la LAN hacia cualquier destino con excepción de Telnet. Para un entorno de producción se recomienda adoptar una política de deny all by default donde solo se permita explícitamente el tráfico necesario. Esto reduciría significativamente la superficie de ataque.
Recomendación 5 — Configurar logs centralizados
Se recomienda implementar un servidor de logs centralizado (syslog) para recolectar eventos de pfSense, Windows Server y Ubuntu Server en un único punto. Esto facilitaría la auditoría de accesos, la detección de incidentes de seguridad y el cumplimiento normativo.
Recomendación 6 — Actualizar las listas negras de SquidGuard periódicamente
Las listas negras de dominios para filtrado de contenido web deben actualizarse periódicamente para incluir nuevos sitios no autorizados. Se recomienda configurar una tarea programada en pfSense para actualizar automáticamente las listas negras de SquidGuard en intervalos regulares.
Recomendación 7 — Implementar VPN para acceso remoto seguro
Para permitir que los empleados trabajen de forma remota con acceso a los recursos internos de la organización, se recomienda implementar una solución VPN en pfSense (OpenVPN o WireGuard). Esto garantizaría que el acceso remoto se realice siempre sobre un canal cifrado y autenticado.
Recomendación 8 — Realizar pruebas de penetración periódicas
Se recomienda realizar pruebas de penetración periódicas sobre la infraestructura para identificar vulnerabilidades antes de que sean explotadas por actores maliciosos. Herramientas como Nmap, Metasploit y Nessus pueden ser útiles para este propósito en un entorno controlado.