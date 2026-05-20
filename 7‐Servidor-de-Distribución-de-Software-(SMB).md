7. Servidor de Distribución de Software

7.1 Justificación de la Ubicación

El servidor de distribución de software fue implementado en la zona de Servidores Internos (OPT1) y no en la DMZ, por las siguientes razones de seguridad:

- El repositorio de software contiene instaladores y herramientas internas de la organización que no deben ser accesibles desde Internet.
- Solo los analistas del grupo SoporteTecnico deben tener acceso autorizado al recurso.
- Al estar ubicado en la zona de servidores internos, pfSense puede controlar y restringir el acceso desde otras zonas de la red.
- Un servidor de archivos expuesto en la DMZ representaría un vector de ataque innecesario.

------------------------------------------------------------

7.2 Protocolo Seleccionado — SMB

Se seleccionó el protocolo SMB (Server Message Block) sobre FTP por las siguientes razones:

- SMB está integrado de forma nativa en Windows Server y en los clientes Windows, sin requerir software adicional.
- Permite integración directa con Active Directory para autenticación y control de acceso basado en grupos.
- Es el protocolo estándar para compartir archivos en redes empresariales Windows.
- Soporta cifrado de tráfico en versiones modernas como SMB 3.x.

------------------------------------------------------------

7.3 Configuración del Recurso Compartido

El recurso compartido fue creado en el servidor SRV-AD01 utilizando el asistente “New Share Wizard” de Server Manager.

Ruta local del recurso:

C:\Shares\Software

------------------------------------------------------------

Parámetros del Recurso Compartido

| Parámetro                  | Valor |
|-----------------------------|-------|
| Nombre del recurso          | Software |
| Descripción                 | Repositorio de software autorizado |
| Ruta UNC                    | \\192.168.1.100\Software |
| Protocolo                   | SMB |
| Cifrado                     | Deshabilitado (red interna) |
| Access-based enumeration    | Habilitado |

------------------------------------------------------------

7.4 Control de Acceso al Recurso Compartido

El acceso al recurso compartido fue configurado utilizando permisos NTFS y permisos de recurso compartido integrados con Active Directory.

Permisos configurados:

| Grupo / Usuario      | Permisos |
|----------------------|-----------|
| SoporteTecnico       | Lectura y Escritura |
| Empleados            | Sin acceso |
| Administrators       | Control total |

De esta manera, únicamente los usuarios pertenecientes al grupo SoporteTecnico pueden acceder al repositorio de software corporativo.

------------------------------------------------------------

7.5 Validación de Acceso

La validación fue realizada iniciando sesión con usuarios de diferentes roles dentro del dominio.

------------------------------------------------------------

Validación con usuario csoporte (Soporte Técnico)

| Acción | Resultado Esperado | Resultado Obtenido |
|--------|--------------------|--------------------|
| Acceder a \\192.168.1.100\Software | Permitido | ✅ Acceso exitoso |
| Descargar instaladores | Permitido | ✅ Funcionando correctamente |
| Crear archivos | Permitido | ✅ Escritura autorizada |

------------------------------------------------------------

Validación con usuario jempleado (Empleado)

| Acción | Resultado Esperado | Resultado Obtenido |
|--------|--------------------|--------------------|
| Acceder a \\192.168.1.100\Software | Bloqueado | ✅ Acceso denegado |
| Visualizar contenido compartido | Bloqueado | ✅ Sin permisos |

------------------------------------------------------------

7.6 Relación con los Requerimientos del Proyecto

| Requerimiento | Implementación |
|----------------|----------------|
| R5 — Distribución de software autorizada | Recurso SMB centralizado |
| R1 — Segmentación de red | Servidor ubicado en OPT1 |
| R2 — Control de acceso | Permisos basados en Active Directory |
| R4 — Restricción por roles | Solo SoporteTecnico tiene acceso |