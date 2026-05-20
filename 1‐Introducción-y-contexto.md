1.1 Descripción del proyecto

El presente proyecto consiste en el diseño e implementación de una infraestructura de red empresarial para SurConnect IT Solutions, una empresa colombiana con operaciones en toda Sudamérica dedicada a servicios de outsourcing de TI, ciberseguridad, centros de datos y operaciones en la nube. La compañía cuenta actualmente con aproximadamente 9.000 empleados y proyecta un crecimiento del 30% durante los próximos cinco años, por lo que requiere una infraestructura tecnológica segura, escalable y centralizada.

El proyecto fue desarrollado en el marco del curso Redes y Comunicación de Datos (2026-1) por el equipo DTJ, conformado por tres estudiantes de ingeniería. La solución fue diseñada e implementada completamente en un entorno virtualizado distribuido en tres equipos físicos diferentes, simulando una infraestructura corporativa real con segmentación de red, control de acceso perimetral, autenticación centralizada y servicios empresariales internos.

La infraestructura implementada integra tecnologías ampliamente utilizadas en entornos profesionales, incluyendo pfSense como firewall y router entre zonas, Windows Server 2022 con Active Directory para autenticación centralizada y administración de políticas de seguridad, Ubuntu Server 24.04 con Nginx para el portal web corporativo y SMB para distribución controlada de software. Todo el entorno fue desplegado utilizando VirtualBox y UTM, permitiendo reproducir un escenario empresarial completo utilizando únicamente equipos personales y software gratuito.

La solución desarrollada incluye segmentación de red mediante zonas LAN, Servidores Internos, DMZ y WAN, aplicación de reglas de firewall, filtrado de contenido web con Squid y SquidGuard, políticas de grupo diferenciadas por rol, un portal web corporativo protegido con HTTPS y un servidor SMB con control de acceso basado en grupos de Active Directory.

1.2 Problemática identificada

El Gerente de TI de SurConnect IT Solutions identificó múltiples debilidades críticas en la infraestructura tecnológica actual de la organización. La primera de ellas corresponde a la ausencia de segmentación de red entre servidores, servicios y equipos cliente, situación que expone la red interna a amenazas externas y dificulta la aplicación de controles de seguridad adecuados.

Adicionalmente, la empresa no cuenta con una solución de autenticación centralizada, por lo que cada servidor administra sus propias credenciales de manera independiente. Esto genera inconsistencias administrativas, dificultades de gestión y mayores riesgos de seguridad relacionados con usuarios y contraseñas.

Otro problema identificado es la falta de control sobre el acceso a Internet de los empleados. Actualmente no existe ningún mecanismo de filtrado o restricción de contenido web, permitiendo el acceso a sitios potencialmente inseguros o inapropiados que pueden representar amenazas para la organización.

Asimismo, la administración remota de los servidores no se encuentra controlada ni restringida a protocolos seguros, permitiendo el uso de herramientas inseguras como Telnet, las cuales transmiten credenciales en texto plano y representan un riesgo significativo para la confidencialidad de la información.

Finalmente, la organización no dispone de un portal web corporativo interno que centralice la información institucional y los servicios empresariales, dificultando el acceso organizado a los recursos tecnológicos por parte de los empleados.

1.3 Objetivos del proyecto

Objetivo general

Diseñar e implementar una infraestructura de red empresarial segura y segmentada para SurConnect IT Solutions, integrando servicios de autenticación centralizada, control de acceso perimetral y servicios web corporativos aplicando principios de diseño estructurado y seguridad informática.

Objetivos específicos

• Formular un esquema de direccionamiento IP aplicando metodología VLSM con criterios de eficiencia y escalabilidad.

• Diseñar e implementar una topología de red segmentada en zonas de seguridad diferenciadas: LAN, Servidores Internos, DMZ e Internet.

• Configurar servicios empresariales como Active Directory, DNS, servidor web HTTPS y servidor SMB para distribución de software.

• Implementar políticas de seguridad perimetral mediante pfSense como firewall y controlador de tráfico entre zonas.

• Aplicar políticas de grupo (GPO) diferenciadas según el rol de los usuarios dentro de la organización.

• Implementar filtrado de contenido web utilizando Squid y SquidGuard.

• Validar el funcionamiento de todos los servicios implementados mediante pruebas de conectividad, acceso y seguridad.

1.4 Equipo de trabajo

| Integrante | Rol principal | Responsabilidades específicas |
|------------|----------------|-------------------------------|
| Carva | Servicios Microsoft y autenticación centralizada | Instalación y configuración de Windows Server 2022, Active Directory, DNS, políticas de grupo (GPO) y servidor SMB |
| Tifa | Seguridad perimetral y firewall | Instalación y configuración de pfSense, segmentación de red, reglas de firewall, Squid y SquidGuard |
| Quitian | Infraestructura Linux y servicios web | Instalación de Ubuntu Server ARM64, configuración de Nginx, HTTPS, certificado SSL y portal web corporativo |