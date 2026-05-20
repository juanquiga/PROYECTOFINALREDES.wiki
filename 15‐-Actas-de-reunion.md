14. Actas de Reunión del Proyecto

============================================================
ACTA 001
============================================================

Fecha: 5 de mayo de 2026  
Modalidad: Virtual (Microsoft Teams)  
Asistentes: Carva, Tifa, Quitian  
Duración: 1 hora  

------------------------------------------------------------
Agenda
------------------------------------------------------------

- Lectura y análisis del enunciado del proyecto.
- Asignación de roles por integrante.
- Definición de tecnologías a utilizar.

------------------------------------------------------------
Desarrollo
------------------------------------------------------------

El equipo realizó la lectura completa del enunciado del proyecto final. Se analizaron los siete requerimientos planteados por el Gerente de TI y se discutieron las tecnologías más adecuadas para cumplir cada uno.

Después del análisis técnico, se decidió implementar:

- Windows Server 2022 con Active Directory para autenticación centralizada.
- pfSense como firewall y dispositivo de control perimetral.
- Ubuntu Server 24.04 con Nginx para el servidor web corporativo.

------------------------------------------------------------
Acuerdos
------------------------------------------------------------

- Carva: responsable de Windows Server, Active Directory, DNS y SMB.
- Tifa: responsable de pfSense, firewall y cliente Windows 11.
- Quitian: responsable de Ubuntu Server, Nginx y portal web.

Próxima reunión: 8 de mayo de 2026.

------------------------------------------------------------
Firmas
------------------------------------------------------------

Carva — Tifa — Quitian

============================================================
ACTA 002
============================================================

Fecha: 8 de mayo de 2026  
Modalidad: Virtual (Microsoft Teams)  
Asistentes: Carva, Tifa, Quitian  
Duración: 2 horas  

------------------------------------------------------------
Agenda
------------------------------------------------------------

- Diseño del esquema de direccionamiento IP.
- Definición de la topología de red.
- Descarga de ISOs necesarios.

------------------------------------------------------------
Desarrollo
------------------------------------------------------------

El equipo diseñó el esquema de direccionamiento IP aplicando la metodología VLSM sobre el bloque privado 172.16.0.0/16.

Se calcularon los hosts requeridos para cada zona considerando un crecimiento proyectado del 30%.

Se definieron las siguientes zonas:

- LAN (/18)
- Servidores Internos (/29)
- DMZ (/29)
- WAN (/30)

También se elaboró el diagrama de topología colocando pfSense como dispositivo central de interconexión y control.

------------------------------------------------------------
Acuerdos
------------------------------------------------------------

- Bloque base seleccionado: 172.16.0.0/16
- Carva descarga ISO de Windows Server 2022.
- Tifa descarga ISO de pfSense CE.
- Quitian descarga ISO de Ubuntu Server ARM64.

Próxima reunión: 10 de mayo de 2026.

------------------------------------------------------------
Firmas
------------------------------------------------------------

Carva — Tifa — Quitian

============================================================
ACTA 003
============================================================

Fecha: 10 de mayo de 2026  
Modalidad: Virtual (Microsoft Teams)  
Asistentes: Carva, Tifa, Quitian  
Duración: 1.5 horas  

------------------------------------------------------------
Agenda
------------------------------------------------------------

- Verificación de descargas de ISOs.
- Creación de máquinas virtuales.
- Instalación de sistemas operativos.

------------------------------------------------------------
Desarrollo
------------------------------------------------------------

Cada integrante reportó el avance de instalación de sus máquinas virtuales.

Tifa informó que pfSense ya estaba instalado y las cuatro interfaces configuradas correctamente.

Carva inició la instalación de Windows Server 2022.

Quitian inició la instalación de Ubuntu Server 24.04 ARM64 en UTM debido a la arquitectura Apple Silicon (ARM64).

También se discutió la distribución de las VMs entre los tres equipos físicos.

------------------------------------------------------------
Acuerdos
------------------------------------------------------------

- Tifa verificará las IPs de las cuatro interfaces de pfSense.
- Carva completará la instalación de Windows Server y cambiará el nombre a SRV-AD01.
- Quitian verificará conectividad en Ubuntu Server.

Próxima reunión: 13 de mayo de 2026.

------------------------------------------------------------
Firmas
------------------------------------------------------------

Carva — Tifa — Quitian

============================================================
ACTA 004
============================================================

Fecha: 13 de mayo de 2026  
Modalidad: Presencial (Casa de Tifa)  
Asistentes: Carva, Tifa, Quitian  
Duración: 4 horas  

------------------------------------------------------------
Agenda
------------------------------------------------------------

- Verificación de estado de las VMs.
- Instalación de Active Directory.
- Configuración de Ubuntu con Nginx y HTTPS.

------------------------------------------------------------
Desarrollo
------------------------------------------------------------

El equipo verificó el estado de todas las máquinas virtuales.

Se confirmó que pfSense tenía correctamente configuradas las cuatro interfaces y se desinstaló OpenVPN por no ser necesario para el alcance del proyecto.

Carva instaló el rol Active Directory Domain Services (AD DS) y creó el dominio surconnect.dtj.net.

Quitian configuró Nginx, generó certificados SSL autofirmados mediante OpenSSL y desarrolló el portal web corporativo de SurConnect IT Solutions.

------------------------------------------------------------
Acuerdos
------------------------------------------------------------

- Carva: crear OUs, grupos, usuarios y GPOs.
- Tifa: configurar reglas de firewall.
- Quitian: configurar IP fija y verificar HTTPS.

Próxima reunión: 15 de mayo de 2026.

------------------------------------------------------------
Firmas
------------------------------------------------------------

Carva — Tifa — Quitian

============================================================
ACTA 005
============================================================

Fecha: 15 de mayo de 2026  
Modalidad: Virtual (Microsoft Teams)  
Asistentes: Carva, Tifa, Quitian  
Duración: 3 horas  

------------------------------------------------------------
Agenda
------------------------------------------------------------

- Configuración de GPOs.
- Configuración de reglas de firewall.
- Verificación del servidor web Ubuntu.

------------------------------------------------------------
Desarrollo
------------------------------------------------------------

Carva creó las OUs Empleados y SoporteTecnico, junto con los grupos y usuarios requeridos.

Se configuró:

- Bloqueo de CMD.
- Restricción de Panel de Control.
- Restricción de instalación de software.
- Políticas de contraseña y bloqueo.

Durante la configuración de reglas de firewall, el webConfigurador de pfSense dejó de responder debido a una regla incorrecta.

El problema fue solucionado restaurando la configuración desde el historial mediante la consola de pfSense.

Quitian verificó que Nginx estaba funcionando y el portal cargaba correctamente.

------------------------------------------------------------
Retos Presentados
------------------------------------------------------------

- Reset accidental de pfSense por regla mal configurada.

Solución:

- Restaurar configuración desde el historial usando la opción 15 de la consola.

------------------------------------------------------------
Acuerdos
------------------------------------------------------------

- Tifa: reconfigurar reglas cuidadosamente.
- Carva: instalar cliente Windows 10 y unirlo al dominio.
- Quitian: configurar IP fija con Netplan.

Próxima reunión: 17 de mayo de 2026.

------------------------------------------------------------
Firmas
------------------------------------------------------------

Carva — Tifa — Quitian

============================================================
ACTA 006
============================================================

Fecha: 17 de mayo de 2026  
Modalidad: Presencial (Casa de Tifa)  
Asistentes: Carva, Tifa, Quitian  
Duración: 6 horas  

------------------------------------------------------------
Agenda
------------------------------------------------------------

- Integración de todas las VMs.
- Unión de clientes Windows al dominio.
- Verificación general de servicios.
- Configuración de DNS y SMB.
- Instalación de Squid y SquidGuard.

------------------------------------------------------------
Desarrollo
------------------------------------------------------------

Durante la integración se identificó que las VMs no podían comunicarse entre diferentes equipos físicos debido al uso de redes internas de VirtualBox.

El equipo cambió todas las VMs a modo Adaptador Puente (Bridged), permitiendo conectividad total mediante la misma red WiFi.

Posteriormente se realizaron las siguientes actividades:

- Unión de clientes Windows al dominio.
- Verificación de aplicación de GPOs.
- Configuración del servidor SMB.
- Configuración del DNS interno.
- Instalación de Squid y SquidGuard.
- Verificación de acceso al portal https://dtj.net.

------------------------------------------------------------
Retos Presentados
------------------------------------------------------------

1. La red WiFi universitaria bloqueaba comunicación entre dispositivos.  
   Solución: uso de hotspot personal.

2. La IP de Ubuntu cambiaba constantemente.  
   Solución: configuración de IP fija mediante Netplan.

3. Listas negras de SquidGuard descontinuadas.  
   Solución: uso de repositorio alternativo.

4. WebConfigurador de pfSense inaccesible.  
   Solución: reconfiguración de IP LAN desde consola.

------------------------------------------------------------
Acuerdos
------------------------------------------------------------

- Usar hotspot personal durante la sustentación.
- Grabar el video el 18 de mayo.
- Finalizar la Wiki en GitHub el 18 de mayo en la noche.
- Entregar antes de las 11 PM del 19 de mayo.

------------------------------------------------------------
Firmas
------------------------------------------------------------

Carva — Tifa — Quitian

============================================================
ACTA 007
============================================================

Fecha: 18 de mayo de 2026  
Modalidad: Presencial  
Asistentes: Carva, Tifa, Quitian  
Duración: 3 horas  

------------------------------------------------------------
Agenda
------------------------------------------------------------

- Verificación final de servicios.
- Grabación del video demostrativo.
- Elaboración de la Wiki en GitHub.

------------------------------------------------------------
Desarrollo
------------------------------------------------------------

El equipo realizó la validación final de toda la infraestructura utilizando el hotspot personal para garantizar estabilidad y consistencia de direcciones IP.

Se verificó el funcionamiento correcto de:

- Portal web HTTPS.
- Active Directory.
- DNS interno.
- Reglas de firewall en pfSense.
- Servidor SMB.
- Políticas de grupo.

Posteriormente se grabó el video demostrativo mostrando todos los requerimientos implementados y se finalizó la documentación técnica en GitHub Wiki.

------------------------------------------------------------
Acuerdos
------------------------------------------------------------

- Subir entregables antes de las 11 PM del 19 de mayo.
- Llegar con anticipación a la sustentación.
- Utilizar el mismo hotspot del día de grabación.

------------------------------------------------------------
Firmas
------------------------------------------------------------

Carva — Tifa — Quitian