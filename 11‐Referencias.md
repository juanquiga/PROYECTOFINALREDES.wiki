11.3 Uso específico de la IA en el proyecto
El asistente de IA Claude fue utilizado como guía técnica a lo largo de todo el desarrollo del proyecto. A continuación se detallan las áreas específicas donde se utilizó:
Diseño de red y direccionamiento IP

Orientación para aplicar la metodología VLSM al esquema de direccionamiento
Verificación de cálculos de subredes, máscaras y rangos de hosts
Justificación de la selección de prefijos por zona

Instalación y configuración de pfSense

Guía paso a paso para la instalación de pfSense en VirtualBox
Configuración de las 4 interfaces de red (WAN, LAN, OPT1, OPT2)
Resolución de problemas de acceso al webConfigurador
Instalación de paquetes Squid y SquidGuard desde consola

Configuración de Active Directory

Instalación del rol AD DS en Windows Server 2022
Creación del dominio surconnect.dtj.net
Creación de OUs, grupos y usuarios
Configuración de GPOs para cada rol

Servidor web Ubuntu con Nginx

Configuración de IP estática con netplan
Instalación y configuración de Nginx
Generación del certificado SSL autofirmado con OpenSSL
Configuración de redirección HTTP a HTTPS

Servidor SMB

Creación del recurso compartido en Windows Server
Configuración de permisos NTFS por grupo de Active Directory
Verificación del acceso desde clientes del dominio

Resolución de problemas

Diagnóstico de problemas de conectividad entre VMs
Solución al reset accidental de pfSense
Guía para restaurar configuraciones desde el historial de pfSense


11.4 Validación de las respuestas de la IA
El equipo DTJ adoptó las siguientes prácticas para validar la veracidad y aplicabilidad de las respuestas proporcionadas por el asistente de IA:
Verificación práctica:
Cada instrucción proporcionada por Claude fue ejecutada en el entorno real y verificada con capturas de pantalla. Si una instrucción no producía el resultado esperado, se reportaba al asistente y se buscaba una solución alternativa.
Contraste con documentación oficial:
Las configuraciones sugeridas fueron contrastadas con la documentación oficial de cada tecnología:

Documentación de pfSense: https://docs.netgate.com/pfsense/en/latest/
Documentación de Microsoft Active Directory: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview
Documentación de Nginx: https://nginx.org/en/docs/
Documentación de Ubuntu Server: https://ubuntu.com/server/docs

Criterio técnico del equipo:
Los estudiantes evaluaron cada sugerencia con el conocimiento adquirido en el curso de Redes y Comunicación de Datos, rechazando o adaptando las instrucciones cuando no correspondían al contexto específico del proyecto.
Iteración y corrección:
Cuando una solución propuesta por la IA no funcionaba, el equipo documentó el error, lo reportó al asistente con capturas de pantalla, y trabajó iterativamente hasta encontrar la solución correcta. Este proceso de prueba y error fue fundamental para el aprendizaje del equipo.

11.5 Limitaciones identificadas en el uso de IA

El asistente no tiene acceso directo al entorno virtualizado, por lo que algunas sugerencias debieron adaptarse a la situación específica del proyecto
Las versiones de software y comandos exactos a veces diferían entre lo sugerido y lo disponible en el entorno real
Para problemas muy específicos del entorno (como el reset accidental de pfSense) fue necesario combinar las sugerencias de la IA con investigación adicional en foros y documentación oficial
