12. Conclusiones y Recomendaciones

============================================================
12.1 Conclusiones
============================================================

Conclusión 1 — Segmentación de red como principio fundamental de seguridad

La implementación de zonas de seguridad diferenciadas (LAN, Servidores Internos, DMZ y WAN) demostró ser el fundamento sobre el cual se construye toda la seguridad perimetral de la red. Al separar los servidores internos de la DMZ y de la LAN mediante pfSense, se garantiza que una eventual vulnerabilidad en el servidor web no comprometa directamente el directorio de usuarios ni los archivos internos de la organización.

Esta arquitectura refleja el principio de defensa en profundidad ampliamente adoptado en la industria y permite aplicar controles específicos según el nivel de exposición de cada servicio.

------------------------------------------------------------

Conclusión 2 — La autenticación centralizada simplifica la administración y refuerza la seguridad

La implementación de Active Directory con el dominio surconnect.dtj.net demostró que la gestión centralizada de usuarios y políticas reduce significativamente los riesgos de seguridad asociados a credenciales inconsistentes o configuraciones individuales incorrectas.

Con un único directorio centralizado, el administrador puede:

- Aplicar políticas de contraseña.
- Restringir accesos por rol.
- Gestionar usuarios desde un solo punto.
- Implementar políticas de bloqueo de cuentas.
- Administrar permisos de forma uniforme.

Esto elimina la necesidad de configurar manualmente cada equipo cliente y mejora considerablemente la administración de la infraestructura.

------------------------------------------------------------

Conclusión 3 — Las políticas de grupo permiten control granular por rol

La configuración de GPOs diferenciadas por rol (GPO-Empleados y GPO-SoporteTecnico) permitió aplicar el principio de mínimo privilegio de manera eficiente.

Los usuarios normales tienen restricciones sobre:

- Panel de Control.
- Símbolo del sistema (CMD).
- Instalación de software.

Mientras tanto, los analistas de soporte técnico conservan permisos administrativos necesarios para realizar tareas de mantenimiento.

Esto demuestra que Active Directory y las GPOs permiten controlar de forma granular las capacidades de cada usuario según sus responsabilidades dentro de la organización.

------------------------------------------------------------

Conclusión 4 — El DNS interno es clave para la experiencia del usuario

La implementación del servidor DNS interno permitió que los usuarios accedieran al portal corporativo utilizando el nombre de dominio dtj.net en lugar de direcciones IP numéricas.

Esto aporta beneficios importantes:

- Facilita el acceso a los servicios.
- Mejora la experiencia del usuario.
- Reduce errores de conexión.
- Permite futuras migraciones de servidores sin afectar a los clientes.

El DNS interno se confirmó como un componente crítico para el funcionamiento de Active Directory y de los servicios corporativos.

------------------------------------------------------------

Conclusión 5 — Los entornos virtualizados son herramientas poderosas para el aprendizaje

El proyecto demostró que es posible simular una infraestructura empresarial completa utilizando únicamente equipos personales y herramientas gratuitas como:

- VirtualBox.
- UTM.
- pfSense CE.
- Ubuntu Server.
- Windows Server Evaluation.

Esto evidencia que la virtualización es una herramienta accesible y efectiva tanto para aprendizaje como para pruebas de laboratorio antes de implementar soluciones en entornos reales de producción.

------------------------------------------------------------

Conclusión 6 — La distribución de VMs en múltiples equipos físicos introduce complejidad adicional

La distribución de las máquinas virtuales en tres equipos físicos diferentes generó retos de conectividad y sincronización que no existirían en un entorno centralizado.

Problemas como:

- Aislamiento de clientes en redes WiFi.
- Comunicación entre VMs distribuidas.
- Dependencia de redes Bridged.

Demostraron que la infraestructura física subyacente afecta directamente el comportamiento de la red virtualizada.

Este aprendizaje es especialmente relevante para entornos empresariales donde los servicios se distribuyen entre múltiples servidores físicos, racks o datacenters.

============================================================
12.2 Recomendaciones
============================================================

Recomendación 1 — Implementar un controlador de dominio secundario

Se recomienda implementar un segundo Windows Server como controlador de dominio secundario para garantizar alta disponibilidad del servicio de autenticación.

Esto permitiría:

- Replicación automática del directorio.
- Continuidad del servicio ante fallas.
- Eliminación del punto único de falla (SPOF).

------------------------------------------------------------

Recomendación 2 — Obtener un certificado SSL emitido por una CA oficial

El certificado autofirmado utilizado cumple correctamente la función de cifrado, pero genera advertencias de seguridad en los navegadores.

Para un entorno de producción se recomienda utilizar certificados emitidos por una Autoridad Certificadora oficial como:

- Let’s Encrypt.
- DigiCert.
- Sectigo.

Esto aumentaría la confianza de los usuarios y eliminaría advertencias de seguridad.

------------------------------------------------------------

Recomendación 3 — Implementar DHCP en pfSense

Actualmente las direcciones IP están configuradas manualmente.

Se recomienda configurar DHCP en pfSense para:

- Automatizar asignación de direcciones IP.
- Reducir errores de configuración.
- Facilitar incorporación de nuevos dispositivos.
- Centralizar la administración de red.

También podrían configurarse reservas DHCP para servidores críticos.

------------------------------------------------------------

Recomendación 4 — Aplicar políticas de firewall más restrictivas

Las reglas actuales permiten gran parte del tráfico desde la LAN.

En producción se recomienda adoptar el modelo:

“Deny All by Default”

y permitir únicamente el tráfico estrictamente necesario.

Esto reduciría considerablemente la superficie de ataque y fortalecería la seguridad perimetral.

------------------------------------------------------------

Recomendación 5 — Implementar un sistema centralizado de logs

Se recomienda implementar un servidor Syslog centralizado para recopilar eventos provenientes de:

- pfSense.
- Windows Server.
- Ubuntu Server.

Esto facilitaría:

- Auditorías de seguridad.
- Monitoreo de incidentes.
- Correlación de eventos.
- Detección temprana de ataques.

------------------------------------------------------------

Recomendación 6 — Mantener actualizadas las listas negras de SquidGuard

Las listas negras utilizadas por SquidGuard deben actualizarse periódicamente para mantener la efectividad del filtrado web.

Se recomienda:

- Automatizar actualizaciones.
- Programar tareas periódicas.
- Utilizar fuentes confiables de reputación web.

Esto permitirá bloquear nuevos dominios maliciosos o contenido no autorizado.

------------------------------------------------------------

Recomendación 7 — Implementar VPN para acceso remoto seguro

Para permitir acceso remoto a empleados y administradores se recomienda implementar una solución VPN sobre pfSense, como:

- OpenVPN.
- WireGuard.

Esto garantizaría:

- Cifrado del tráfico remoto.
- Autenticación segura.
- Protección de credenciales.
- Acceso seguro a recursos internos.

------------------------------------------------------------

Recomendación 8 — Realizar pruebas de penetración periódicas

Se recomienda ejecutar pruebas de penetración periódicas para identificar vulnerabilidades antes de que puedan ser explotadas.

Herramientas recomendadas:

- Nmap.
- Metasploit.
- Nessus.

Estas pruebas deben realizarse únicamente en entornos autorizados y controlados como parte de un programa continuo de seguridad informática.