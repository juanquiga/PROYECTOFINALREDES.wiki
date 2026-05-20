3. Esquema de Direccionamiento IP

3.1 Justificación del Bloque Base

El bloque de direcciones seleccionado para la red de SurConnect IT Solutions es 172.16.0.0/16, perteneciente al rango de direcciones privadas definido en el RFC 1918 — Address Allocation for Private Internets.

Este bloque fue elegido por las siguientes razones:

- Ofrece hasta 65.534 hosts disponibles, suficiente para albergar todas las zonas con amplio margen de crecimiento.
- Es ampliamente utilizado en redes empresariales de mediana y gran escala.
- Permite derivar subredes de distintos tamaños mediante VLSM, optimizando el uso del espacio de direcciones.

------------------------------------------------------------

3.2 Metodología de Diseño — VLSM

Se aplicó la metodología VLSM (Variable Length Subnet Masking) para asignar a cada zona exactamente el espacio de direcciones necesario, evitando el desperdicio de IPs.

El proceso siguió las siguientes preguntas guía del diseño estructurado:

¿Cuántas zonas de red existen?

- Cuatro zonas:
  - LAN
  - Servidores Internos
  - DMZ
  - WAN

------------------------------------------------------------

¿Cuántos hosts requiere cada zona considerando un crecimiento proyectado del 30%?

| Zona                    | Hosts actuales | Crecimiento proyectado | Hosts requeridos |
|-------------------------|----------------|------------------------|------------------|
| LAN                     | 9.000 empleados | 9.000 × 1.30          | 11.700           |
| Servidores Internos     | 2 servidores    | Con margen            | 3                |
| DMZ                     | 1 servidor      | Con margen            | 2                |
| WAN                     | 2 hosts         | Sin crecimiento       | 2                |

------------------------------------------------------------

3.3 Asignación de Subredes

| Zona                    | Subred             | Máscara               | Hosts Disponibles |
|-------------------------|--------------------|-----------------------|-------------------|
| LAN                     | 172.16.0.0/18      | 255.255.192.0         | 16.382            |
| Servidores Internos     | 172.16.64.0/29     | 255.255.255.248       | 6                 |
| DMZ                     | 172.16.64.8/29     | 255.255.255.248       | 6                 |
| WAN                     | 172.16.64.16/30    | 255.255.255.252       | 2                 |

------------------------------------------------------------

3.4 Justificación Técnica del Diseño

La subred LAN fue dimensionada con una máscara /18 debido a que proporciona más de 16.000 hosts utilizables, suficiente para cubrir los 11.700 hosts requeridos considerando el crecimiento proyectado de la empresa.

Las zonas de Servidores Internos y DMZ fueron configuradas con máscaras /29 debido a que únicamente requieren pocos dispositivos y esta máscara proporciona seis hosts utilizables, suficientes para crecimiento futuro sin desperdiciar direcciones IP.

La zona WAN utiliza una máscara /30, ideal para enlaces punto a punto, ya que proporciona exactamente dos direcciones IP utilizables.

------------------------------------------------------------

3.5 Nota sobre la Implementación

Durante la implementación en entorno virtualizado con máquinas virtuales distribuidas en tres equipos físicos conectados por WiFi, fue necesario adaptar el esquema de direccionamiento para permitir la comunicación entre las VMs a través de la red inalámbrica.

Las máquinas virtuales fueron configuradas en modo Bridged (Adaptador Puente), lo que les permitió obtener direcciones IP del rango del router WiFi (192.168.1.x).

Sin embargo, el esquema de direccionamiento original basado en 172.16.x.x se mantuvo como referencia oficial de diseño para la documentación y la arquitectura lógica de la red.


TABLAS DE SUBNETEO

ZONA LAN — 172.16.0.0/18
Campo                         Valor
------------------------------------------------
Dirección de red              172.16.0.0
Máscara                       255.255.192.0
Prefijo                       /18
Gateway (pfSense LAN)         172.16.0.1
Rango de hosts                172.16.0.2 — 172.16.63.254
Broadcast                     172.16.63.255
Hosts útiles                  16.382

------------------------------------------------

ZONA SERVIDORES INTERNOS — 172.16.64.0/29
Campo                         Valor
------------------------------------------------
Dirección de red              172.16.64.0
Máscara                       255.255.255.248
Prefijo                       /29
Gateway (pfSense INT)         172.16.64.1
Rango de hosts                172.16.64.2 — 172.16.64.6
Broadcast                     172.16.64.7
Hosts útiles                  6

Asignación sugerida:
• 172.16.64.2 → Windows Server (Active Directory + DNS)
• 172.16.64.3 → Servidor de archivos (SMB)

------------------------------------------------

ZONA DMZ — 172.16.64.8/29
Campo                         Valor
------------------------------------------------
Dirección de red              172.16.64.8
Máscara                       255.255.255.248
Prefijo                       /29
Gateway (pfSense DMZ)         172.16.64.9
Rango de hosts                172.16.64.10 — 172.16.64.14
Broadcast                     172.16.64.15
Hosts útiles                  6

Asignación sugerida:
• 172.16.64.10 → Servidor Web (Nginx / HTTPS)

------------------------------------------------

ZONA WAN — 172.16.64.16/30
Campo                         Valor
------------------------------------------------
Dirección de red              172.16.64.16
Máscara                       255.255.255.252
Prefijo                       /30
Gateway (Internet simulado)   172.16.64.17
Rango de hosts                172.16.64.17 — 172.16.64.18
Broadcast                     172.16.64.19
Hosts útiles                  2