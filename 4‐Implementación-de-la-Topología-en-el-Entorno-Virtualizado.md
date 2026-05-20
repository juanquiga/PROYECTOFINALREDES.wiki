4. Virtualización y Redes Virtuales

4.1 Selección y Justificación del Hipervisor

El equipo seleccionó dos hipervisores distintos según las características y compatibilidad de cada equipo físico utilizado durante el desarrollo del proyecto.

------------------------------------------------------------

VirtualBox 7.x (Carva y Tifa — Windows)

VirtualBox fue seleccionado por las siguientes razones:

- Es gratuito y de código abierto.
- Compatible con Windows 10 y Windows 11.
- Soporta múltiples adaptadores de red por máquina virtual.
- Permite utilizar modos de red como:
  - Bridged Adapter (Adaptador Puente)
  - Internal Network (Red Interna)
- Facilita la creación de redes virtuales internas con nombres personalizados como:
  - LAN-QCC
  - SRV-QCC
  - DMZ-QCC
- Cuenta con amplia documentación y una gran comunidad de soporte.

------------------------------------------------------------

UTM (Quitian — Mac M4)

UTM fue seleccionado debido a las limitaciones de compatibilidad de los equipos Apple Silicon (ARM64).

Las razones principales fueron:

- Es uno de los pocos hipervisores compatibles con arquitectura ARM64 en macOS.
- Está basado en QEMU, permitiendo emulación y virtualización de sistemas ARM.
- Compatible con imágenes ISO de Ubuntu Server ARM64.
- Posee una interfaz gráfica intuitiva y optimizada para macOS.

------------------------------------------------------------

4.2 Configuración de Redes Virtuales

Para aislar cada zona de red se configuraron redes virtuales específicas dentro de VirtualBox y UTM.

La asignación realizada fue la siguiente:

| Red Virtual               | Zona                  | Interfaz pfSense |
|----------------------------|-----------------------|------------------|
| LAN-QCC                    | LAN                   | em1              |
| SRV-QCC                    | Servidores Internos   | em2              |
| DMZ-QCC                    | DMZ                   | em3              |
| Adaptador Puente WiFi      | WAN                   | em0              |

------------------------------------------------------------

Reto Encontrado Durante la Implementación

Durante las pruebas de conectividad se identificó que la red WiFi de la universidad bloqueaba la comunicación directa entre dispositivos conectados, afectando la interacción entre las máquinas virtuales distribuidas en diferentes equipos físicos.

Para solucionar este problema durante la sustentación, el equipo utilizó un hotspot personal generado desde un teléfono móvil, permitiendo:

- Comunicación completa entre todos los equipos.
- Conectividad estable entre las máquinas virtuales.
- Correcto funcionamiento de los servicios de red y pruebas de acceso.