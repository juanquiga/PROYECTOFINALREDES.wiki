9. Resultados y Análisis

9.1 Documentación del Esquema de Direccionamiento IP

El proceso de diseño del esquema de direccionamiento siguió la metodología VLSM aplicando las preguntas guía del diseño estructurado vistas en clase.

------------------------------------------------------------

Pregunta 1 — ¿Cuántas zonas de red existen?

Se identificaron cuatro zonas principales:

- LAN
- Servidores Internos
- DMZ
- WAN

------------------------------------------------------------

Pregunta 2 — ¿Cuántos hosts requiere cada zona?

Se calculó el número de hosts requeridos considerando un crecimiento proyectado del 30%.

| Zona                    | Hosts requeridos |
|-------------------------|------------------|
| LAN                     | 9.000 × 1.30 = 11.700 hosts |
| Servidores Internos     | 3 hosts (con margen de crecimiento) |
| DMZ                     | 2 hosts (con margen de crecimiento) |
| WAN                     | 2 hosts (enlace punto a punto, sin crecimiento) |

------------------------------------------------------------

Pregunta 3 — ¿Qué prefijo es el más eficiente?

Se seleccionó el prefijo más pequeño que supera el número de hosts requeridos para cada zona, logrando un uso eficiente del espacio de direccionamiento IP.

Las tablas completas de subneteo y direccionamiento se encuentran documentadas en la Sección 3 de esta wiki.

------------------------------------------------------------

9.2 Descripción y Justificación de la Arquitectura

La arquitectura implementada responde a cada uno de los requerimientos planteados por el Gerente de TI.

| Requerimiento | Problema Identificado | Solución Implementada | Resultado |
|----------------|----------------------|------------------------|------------|
| R1 | Servidores no segmentados | pfSense con 4 zonas diferenciadas | ✅ LAN, Servidores, DMZ e Internet separados |
| R2 | Administración remota no controlada | Reglas de firewall bloqueando Telnet | ✅ Solo SSH y RDP autorizados |
| R3 | Internet sin filtrar | Squid + SquidGuard en pfSense | ✅ Proxy con filtrado de contenido adulto |
| R4 | Sin plataforma definida | Windows 10/11 clientes, Windows Server 2022 y Ubuntu Server | ✅ Plataforma seleccionada y justificada |
| R5 | Sin autenticación centralizada | Active Directory con dominio surconnect.dtj.net | ✅ Autenticación centralizada con GPOs por rol |
| R6 | Sin distribución de software | Servidor SMB restringido a SoporteTecnico | ✅ Repositorio accesible solo por soporte |
| R7 | Sin portal web corporativo | Nginx en DMZ con HTTPS y dominio dtj.net | ✅ Portal accesible desde la LAN mediante DNS interno |

------------------------------------------------------------

9.3 Proceso de Montaje, Configuración y Validación

Fase 1 — Diseño (Semana 1)

- Definición del bloque de direcciones y esquema VLSM.
- Selección de tecnologías y sistemas operativos.
- Diseño del diagrama de topología.

------------------------------------------------------------

Fase 2 — Implementación Individual (Semana 2)

Carva:

- Instalación de Windows Server.
- Configuración de Active Directory.
- Configuración de DNS.
- Configuración de SMB.

Tifa:

- Instalación de pfSense.
- Configuración de interfaces.
- Creación de reglas de firewall.

Quitian:

- Instalación de Ubuntu Server.
- Configuración de Nginx.
- Configuración de HTTPS.
- Desarrollo de la página web corporativa.

------------------------------------------------------------

Fase 3 — Integración

- Conexión de todas las máquinas virtuales mediante WiFi en modo Bridged.
- Unión de clientes Windows al dominio surconnect.dtj.net.
- Verificación de conectividad entre todas las zonas.
- Validación de políticas de grupo y acceso al portal web.

------------------------------------------------------------

Fase 4 — Verificación y Documentación

- Capturas de pantalla de todos los servicios funcionando.
- Documentación técnica en Wiki de GitHub.
- Grabación del video demostrativo.

------------------------------------------------------------

9.4 Validación de Políticas de Acceso por Rol

Usuario: jempleado — Empleado Normal

| Política | Configurada en | Resultado de Validación |
|-----------|----------------|--------------------------|
| CMD deshabilitado | GPO-Empleados | ✅ “El administrador ha deshabilitado el símbolo del sistema” |
| Panel de Control deshabilitado | GPO-Empleados | ✅ Acceso denegado |
| Instalación de software restringida | GPO-Empleados | ✅ Sin permisos de instalación |
| Cuenta de invitado deshabilitada | GPO-Empleados | ✅ Cuenta Guest deshabilitada |
| Contraseña mínima de 10 caracteres | GPO-Empleados | ✅ Política aplicada |
| Bloqueo tras 3 intentos fallidos | GPO-Empleados | ✅ Bloqueo funcionando |
| Acceso al portal web | Regla pfSense | ✅ https://dtj.net accesible |

------------------------------------------------------------

Usuario: csoporte — Soporte Técnico

| Política | Configurada en | Resultado de Validación |
|-----------|----------------|--------------------------|
| CMD habilitado | GPO-SoporteTecnico | ✅ CMD abre normalmente |
| Acceso al recurso SMB | Permisos NTFS | ✅ \\192.168.1.100\Software accesible |
| Panel de Control habilitado | GPO-SoporteTecnico | ✅ Panel de Control accesible |
| Contraseña mínima de 10 caracteres | GPO-SoporteTecnico | ✅ Política aplicada |
| Bloqueo tras 3 intentos fallidos | GPO-SoporteTecnico | ✅ Bloqueo funcionando |

------------------------------------------------------------

9.5 Validación del Servidor Web

Caso 1 — Acceso Permitido desde la LAN

| Parámetro | Valor |
|------------|-------|
| Cliente | CLI-W01-Carva (Windows 10) |
| Usuario | SURCONNECT\jempleado |
| URL | https://dtj.net/ |
| DNS | dtj.net → 192.168.1.16 ✅ |
| HTTPS | Certificado autofirmado activo ✅ |
| Portal | SurConnect IT Solutions visible ✅ |
| Resultado | ✅ Acceso permitido |

------------------------------------------------------------

Caso 2 — Redirección HTTP a HTTPS

| Parámetro | Valor |
|------------|-------|
| URL ingresada | http://dtj.net/ |
| Redirección | 301 → https://dtj.net/ |
| Resultado | ✅ Redirección automática funcionando |

------------------------------------------------------------

Caso 3 — Resolución DNS

nslookup dtj.net 192.168.1.100

Servidor: Unknown
Address: 192.168.1.100

Nombre: dtj.net
Address: 192.168.1.16

Resultado:

✅ El DNS interno resuelve correctamente el dominio corporativo.

------------------------------------------------------------

9.6 Evaluación ante Escenarios de Falla Simulada

Escenario 1 — Apagado del Windows Server

Descripción:

Se simuló la falla del servidor de autenticación SRV-AD01 apagándolo abruptamente durante una sesión activa.

------------------------------------------------------------

Comportamiento Observado

- Los equipos con sesión iniciada continuaron funcionando utilizando credenciales en caché.
- Los nuevos inicios de sesión fallaron mostrando:
  “El servidor de inicio de sesión no está disponible”.
- El portal web continuó funcionando debido a que Ubuntu no depende del Windows Server.
- pfSense siguió enrutando tráfico normalmente.

------------------------------------------------------------

Análisis

Este comportamiento corresponde al funcionamiento esperado de Active Directory.

Windows almacena credenciales en caché para permitir acceso temporal aun cuando el controlador de dominio no está disponible.

------------------------------------------------------------

Mejora Propuesta

Implementar un segundo controlador de dominio (DC secundario) con replicación automática para eliminar el punto único de falla (SPOF).

------------------------------------------------------------

Escenario 2 — Pérdida de Conectividad WiFi

Descripción:

Durante el desarrollo del proyecto, el equipo de Carva se apagó inesperadamente, perdiendo conectividad con el Windows Server.

------------------------------------------------------------

Comportamiento Observado

- Los pings al Windows Server dejaron de responder.
- Los clientes perdieron resolución DNS.
- El portal web dejó de funcionar por nombre (dtj.net), aunque seguía accesible mediante IP.

------------------------------------------------------------

Análisis

El incidente evidenció la dependencia crítica del servicio DNS en la infraestructura.

Sin DNS funcional:

- Los clientes no pueden resolver nombres.
- Los equipos no pueden localizar el controlador de dominio.
- Los servicios dependientes del dominio fallan parcialmente.

------------------------------------------------------------

Mejora Propuesta

- Configurar un servidor DNS secundario.
- Implementar redundancia DNS en pfSense.
- Añadir alta disponibilidad para servicios críticos.

------------------------------------------------------------

9.7 Análisis General de la Infraestructura

Fortalezas de la Implementación

- Segmentación clara en zonas de seguridad.
- Control de acceso perimetral mediante pfSense.
- Autenticación centralizada funcional mediante Active Directory.
- Políticas diferenciadas por rol utilizando GPOs.
- Portal web corporativo accesible mediante HTTPS.
- Servidor SMB con permisos basados en grupos de Active Directory.
- DNS interno funcional para resolución de nombres corporativos.

------------------------------------------------------------

Áreas de Mejora Identificadas

- Implementar un controlador de dominio secundario para alta disponibilidad.
- Utilizar certificados SSL emitidos por una CA oficial como Let's Encrypt.
- Configurar DHCP centralizado en pfSense.
- Aplicar reglas de firewall más granulares siguiendo mínimo privilegio estricto.
- Implementar logs centralizados para auditoría y monitoreo de accesos.