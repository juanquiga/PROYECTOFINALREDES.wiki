11. Uso de Inteligencia Artificial en el Proyecto

11.1 Herramienta de IA Utilizada

Durante el desarrollo del proyecto, el equipo DTJ utilizó asistentes de inteligencia artificial como apoyo técnico para investigación, resolución de problemas y validación de configuraciones relacionadas con redes, servidores y virtualización.

La IA fue utilizada como herramienta de acompañamiento técnico y aprendizaje, complementando los conocimientos adquiridos en el curso de Redes y Comunicación de Datos.

https://chatgpt.com/share/6a0d2e08-2024-83e9-af5a-d1143106b225

------------------------------------------------------------

11.2 Objetivo del Uso de IA

El objetivo principal del uso de IA fue:

- Resolver dudas técnicas durante la implementación.
- Obtener orientación sobre configuraciones de red y servidores.
- Diagnosticar errores de conectividad y servicios.
- Comprender conceptos avanzados de infraestructura y seguridad.
- Acelerar el proceso de investigación y documentación.

La IA no reemplazó el trabajo práctico del equipo, ya que todas las configuraciones fueron implementadas, probadas y validadas manualmente en el entorno virtualizado.

------------------------------------------------------------

11.3 Uso Específico de la IA en el Proyecto

El asistente de IA Claude fue utilizado como guía técnica a lo largo del desarrollo del proyecto.

------------------------------------------------------------

Diseño de Red y Direccionamiento IP

- Orientación para aplicar la metodología VLSM al esquema de direccionamiento.
- Verificación de cálculos de subredes, máscaras y rangos de hosts.
- Justificación de la selección de prefijos para cada zona de red.

------------------------------------------------------------

Instalación y Configuración de pfSense

- Guía paso a paso para la instalación de pfSense en VirtualBox.
- Configuración de las interfaces WAN, LAN, OPT1 y OPT2.
- Resolución de problemas relacionados con el acceso al webConfigurador.
- Instalación de paquetes Squid y SquidGuard desde consola.

------------------------------------------------------------

Configuración de Active Directory

- Instalación del rol Active Directory Domain Services (AD DS).
- Creación del dominio surconnect.dtj.net.
- Creación de OUs, grupos y usuarios.
- Configuración de GPOs diferenciadas por rol.

------------------------------------------------------------

Servidor Web Ubuntu con Nginx

- Configuración de IP estática utilizando Netplan.
- Instalación y configuración de Nginx.
- Generación de certificados SSL autofirmados con OpenSSL.
- Configuración de redirección automática HTTP → HTTPS.

------------------------------------------------------------

Servidor SMB

- Creación del recurso compartido en Windows Server.
- Configuración de permisos NTFS mediante grupos de Active Directory.
- Verificación de acceso desde clientes unidos al dominio.

------------------------------------------------------------

Resolución de Problemas

- Diagnóstico de problemas de conectividad entre máquinas virtuales.
- Recuperación del acceso al webConfigurador de pfSense.
- Restauración de configuraciones después de errores en reglas de firewall.
- Solución de problemas relacionados con DNS y unión al dominio.

------------------------------------------------------------

11.4 Validación de las Respuestas de la IA

El equipo DTJ adoptó diferentes mecanismos para validar la veracidad y aplicabilidad de las respuestas generadas por la IA.

------------------------------------------------------------

Verificación Práctica

Cada instrucción proporcionada por la IA fue ejecutada directamente en el entorno virtualizado del proyecto.

Las configuraciones fueron verificadas mediante:

- Pruebas de conectividad.
- Capturas de pantalla.
- Validación funcional de servicios.
- Verificación de acceso y autenticación.

Cuando una instrucción no producía el resultado esperado, se realizaban pruebas adicionales hasta encontrar una solución funcional.

------------------------------------------------------------

Contraste con Documentación Oficial

Las configuraciones sugeridas fueron comparadas con la documentación oficial de cada tecnología utilizada.

Fuentes consultadas:

- pfSense:
  https://docs.netgate.com/pfsense/en/latest/

- Microsoft Active Directory:
  https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview

- Nginx:
  https://nginx.org/en/docs/

- Ubuntu Server:
  https://ubuntu.com/server/docs

------------------------------------------------------------

Criterio Técnico del Equipo

Las sugerencias proporcionadas por la IA fueron evaluadas utilizando los conocimientos adquiridos durante el curso.

El equipo adaptó o descartó instrucciones cuando no se ajustaban al contexto específico del entorno virtualizado o a los requerimientos del proyecto.

------------------------------------------------------------

Iteración y Corrección

Cuando una solución propuesta inicialmente no funcionaba correctamente:

- El equipo documentaba el error encontrado.
- Se realizaban pruebas adicionales.
- Se ajustaban parámetros de configuración.
- Se consultaban nuevas alternativas.

Este proceso iterativo permitió fortalecer el aprendizaje práctico del equipo y comprender mejor el funcionamiento real de las tecnologías implementadas.

------------------------------------------------------------

11.5 Limitaciones Identificadas en el Uso de IA

Durante el proyecto también se identificaron algunas limitaciones en el uso de asistentes de inteligencia artificial.

------------------------------------------------------------

Limitaciones Técnicas

- El asistente no tiene acceso directo al entorno virtualizado utilizado por el equipo.
- Algunas configuraciones debieron adaptarse manualmente al entorno específico del proyecto.
- Diferencias entre versiones de software generaban cambios en comandos o rutas de configuración.

------------------------------------------------------------

Problemas Específicos del Entorno

Para incidentes particulares, como:

- Reset accidental de pfSense.
- Problemas de conectividad WiFi.
- Fallos de comunicación entre VMs.

Fue necesario complementar las sugerencias de la IA con:

- Investigación en foros técnicos.
- Documentación oficial.
- Experimentación práctica.

------------------------------------------------------------

Conclusión sobre el Uso de IA

La inteligencia artificial funcionó como una herramienta de apoyo técnico y aprendizaje, permitiendo acelerar procesos de investigación y resolución de problemas.

Sin embargo, el éxito del proyecto dependió principalmente de:

- La implementación práctica realizada por el equipo.
- La validación manual de cada configuración.
- El análisis crítico de las soluciones propuestas.
- La capacidad de adaptación frente a problemas reales de infraestructura.