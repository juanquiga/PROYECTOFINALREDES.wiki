2.1 Topología de Red

La arquitectura propuesta para SurConnect IT Solutions consiste en una red empresarial segmentada en cuatro zonas de seguridad diferenciadas, interconectadas mediante un dispositivo central de control de acceso basado en pfSense.

Esta segmentación responde directamente al requerimiento R1 del proyecto y sigue el principio de mínimo privilegio, donde cada zona únicamente puede acceder a los recursos estrictamente necesarios para su funcionamiento.

Zonas implementadas

| Zona                          | Descripción                                | Subred            |
|-------------------------------|--------------------------------------------|-------------------|
| WAN                           | Enlace hacia Internet                      | 172.16.64.16/30  |
| LAN                           | Red de equipos de empleados                | 172.16.0.0/18    |
| Servidores Internos (OPT1)    | Active Directory, DNS y SMB                | 172.16.64.0/29   |
| DMZ (OPT2)                    | Servidor web corporativo                   | 172.16.64.8/29   |

------------------------------------------------------------

2.2 Diagrama de Topología

                           INTERNET
                                |
                       [ pfSense FW-QCC01 ]
                         /        |        \
                        /         |         \
                     LAN        OPT1       OPT2
               172.16.0.0/18  172.16.64.0/29  172.16.64.8/29
                     |            |              |
              PC Empleados   Windows Server   Ubuntu Server
                (CLI-W01)      (SRV-AD01)    (Nginx + HTTPS)
                                     |
                           AD + DNS + SMB
                                     |
                               Portal dtj.net

------------------------------------------------------------

2.3 Dispositivos y Servicios Implementados

Dispositivo de Control de Acceso — pfSense CE 2.7.2

pfSense fue seleccionado como dispositivo de control de acceso por las siguientes razones:

- Es software libre y gratuito, basado en FreeBSD.
- Cumple simultáneamente funciones de firewall, router y controlador de acceso entre zonas.
- Soporta múltiples interfaces de red virtuales, permitiendo la segmentación de la red.
- Cuenta con interfaz web (webConfigurator) para la administración gráfica de reglas.
- Permite instalar paquetes adicionales como Squid para filtrado de contenido web.

------------------------------------------------------------

Servidor de Autenticación — Windows Server 2022

Windows Server 2022 fue seleccionado para el servidor de autenticación centralizada por las siguientes razones:

- Active Directory Domain Services (AD DS) es una de las soluciones más robustas y documentadas para autenticación centralizada en entornos Windows.
- Las políticas de grupo (GPO) permiten aplicar restricciones diferenciadas por rol de forma nativa.
- Los equipos cliente Windows pueden unirse directamente al dominio sin software adicional.
- La versión de evaluación de 180 días es suficiente para el desarrollo del proyecto.

------------------------------------------------------------

Servidor Web — Ubuntu Server 24.04 LTS con Nginx

Ubuntu Server fue seleccionado para el servidor web por las siguientes razones:

- Es un sistema operativo liviano que consume aproximadamente 512 MB de RAM.
- Nginx es un servidor web de alto rendimiento ampliamente utilizado en entornos de producción.
- Linux es ideal para servidores expuestos en una DMZ debido a su robustez y seguridad.
- La versión ARM64 es compatible con el chip Apple M4 del equipo de Quitian.

------------------------------------------------------------

2.4 Hipervisores Utilizados

| Equipo              | Hipervisor     | Justificación                                                   |
|---------------------|----------------|-----------------------------------------------------------------|
| Carva (Windows)     | VirtualBox 7.x | Gratuito, compatible con Windows y soporta redes internas       |
| Tifa (Windows)      | VirtualBox 7.x | Gratuito, compatible con Windows y soporta redes internas       |
| Quitian (Mac M4)    | UTM            | Única opción compatible con ARM64 en macOS                     |