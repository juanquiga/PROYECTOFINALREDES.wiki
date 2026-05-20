6. Autenticación Centralizada y Políticas de Grupo

6.1 Servicio de Directorio Implementado

Se implementó Active Directory Domain Services (AD DS) en el servidor Windows Server 2022 (SRV-AD01) como solución de autenticación centralizada para todos los equipos cliente de la organización.

Active Directory fue seleccionado sobre alternativas como OpenLDAP por las siguientes razones:

- Las políticas de grupo (GPO) requeridas en el proyecto están diseñadas nativamente para entornos Windows.
- Los equipos cliente Windows pueden unirse al dominio sin software adicional.
- La interfaz gráfica de administración (ADUC y GPMC) facilita la gestión y verificación de configuraciones.
- Es el estándar de la industria para autenticación centralizada en entornos empresariales Windows.

------------------------------------------------------------

6.2 Dominio Configurado

| Parámetro                    | Valor |
|------------------------------|-------|
| Nombre del dominio           | surconnect.dtj.net |
| Nombre NetBIOS               | SURCONNECT |
| Nivel funcional del bosque   | Windows Server 2016 |
| Controlador de dominio       | SRV-AD01 |
| IP del controlador           | 192.168.1.100 |

------------------------------------------------------------

6.3 Estructura Organizativa (OUs)

Con el objetivo de administrar de forma centralizada los usuarios, permisos y políticas de seguridad dentro del dominio corporativo, se implementó una estructura organizativa basada en Unidades Organizativas (OUs) en Active Directory. Esta estructura permite aplicar políticas diferenciadas según el rol de cada usuario dentro de la empresa, siguiendo el principio de mínimo privilegio.

Se crearon dos OUs principales: Empleados y SoporteTecnico. Cada OU contiene sus respectivos grupos de seguridad y usuarios asociados.

Estructura del dominio:

surconnect.dtj.net
│
├── Empleados
│   ├── Grupo: Empleados
│   └── Usuario: jempleado (Juan Empleado)
│
└── SoporteTecnico
    ├── Grupo: SoporteTecnico
    └── Usuario: csoporte (Carlos Soporte)

La OU “Empleados” agrupa a los usuarios normales de la organización, quienes tienen restricciones de seguridad más estrictas mediante políticas de grupo (GPO), como bloqueo del CMD, restricción del Panel de Control y limitación de instalación de software.

Por otro lado, la OU “SoporteTecnico” contiene a los analistas de soporte técnico, quienes requieren permisos administrativos adicionales para realizar tareas de mantenimiento, diagnóstico y soporte sobre los equipos de la organización. Debido a esto, las políticas aplicadas a esta OU son menos restrictivas.

Esta separación lógica mediante OUs facilita la administración centralizada de usuarios y políticas, mejora la organización del directorio activo y permite aplicar configuraciones específicas según el perfil de cada grupo dentro de la empresa.

------------------------------------------------------------

Grupos Creados

| Grupo             | OU                | Tipo     | Ámbito | Descripción |
|-------------------|------------------|----------|---------|-------------|
| Empleados         | Empleados        | Security | Global  | Usuarios normales de la organización |
| SoporteTecnico    | SoporteTecnico   | Security | Global  | Analistas de soporte técnico |

------------------------------------------------------------

Usuarios Creados

| Usuario     | Nombre Completo  | OU                | Grupo             | Contraseña |
|-------------|------------------|------------------|------------------|-------------|
| jempleado   | Juan Empleado    | Empleados        | Empleados        | SurConnect@2026 |
| csoporte    | Carlos Soporte   | SoporteTecnico   | SoporteTecnico   | SurConnect@2026 |

------------------------------------------------------------

6.4 Políticas de Grupo (GPO) Implementadas

Se crearon dos GPOs vinculadas a cada OU para aplicar políticas diferenciadas según el rol del usuario.

------------------------------------------------------------

GPO-Empleados (vinculada a la OU Empleados)

Esta GPO aplica restricciones para los usuarios normales de la organización.

------------------------------------------------------------

Políticas de User Configuration

| Política | Ruta | Valor | Descripción |
|----------|------|--------|-------------|
| Prohibit access to Control Panel | User Config → Policies → Admin Templates → Control Panel | Enabled | Deshabilita el Panel de Control |
| Prevent access to the command prompt | User Config → Policies → Admin Templates → System | Enabled | Deshabilita el CMD |
| Software Restriction Policies | User Config → Policies → Windows Settings → Security Settings | All users except local admins | Restringe instalación de software |

------------------------------------------------------------

Políticas de Computer Configuration

| Política | Ruta | Valor | Descripción |
|----------|------|--------|-------------|
| Minimum password length | Computer Config → Policies → Windows Settings → Security Settings → Account Policies → Password Policy | 10 caracteres | Longitud mínima de contraseña |
| Password must meet complexity requirements | Computer Config → Policies → Windows Settings → Security Settings → Account Policies → Password Policy | Enabled | Requiere mayúsculas, minúsculas, números y caracteres especiales |
| Account lockout threshold | Computer Config → Policies → Windows Settings → Security Settings → Account Policies → Account Lockout Policy | 3 intentos | Bloquea la cuenta tras 3 intentos fallidos |
| Account lockout duration | Computer Config → Policies → Windows Settings → Security Settings → Account Policies → Account Lockout Policy | 30 minutos | Duración del bloqueo |
| Reset account lockout counter after | Computer Config → Policies → Windows Settings → Security Settings → Account Policies → Account Lockout Policy | 30 minutos | Tiempo para resetear contador |
| Guest account status | Computer Config → Policies → Windows Settings → Security Settings → Local Policies → Security Options | Disabled | Deshabilita la cuenta de invitado |

------------------------------------------------------------

GPO-SoporteTecnico (vinculada a la OU SoporteTecnico)

Esta GPO aplica únicamente las políticas base de seguridad para los analistas de soporte técnico, sin restricciones sobre CMD ni Panel de Control.

------------------------------------------------------------

Políticas de Computer Configuration

| Política | Valor | Descripción |
|----------|--------|-------------|
| Minimum password length | 10 caracteres | Longitud mínima de contraseña |
| Password must meet complexity requirements | Enabled | Complejidad de contraseña |
| Account lockout threshold | 3 intentos | Bloqueo tras 3 intentos fallidos |
| Account lockout duration | 30 minutos | Duración del bloqueo |
| Guest account status | Disabled | Deshabilita la cuenta de invitado |

------------------------------------------------------------

Diferencia Clave entre las GPOs

| Restricción | jempleado (Empleados) | csoporte (SoporteTecnico) |
|-------------|------------------------|----------------------------|
| Panel de Control | ❌ Bloqueado | ✅ Permitido |
| CMD | ❌ Bloqueado | ✅ Permitido |
| Instalación de software | ❌ Bloqueada | ✅ Permitida |
| Complejidad de contraseña | ✅ Requerida | ✅ Requerida |
| Bloqueo tras 3 intentos | ✅ Activo | ✅ Activo |
| Cuenta de invitado | ❌ Deshabilitada | ❌ Deshabilitada |

------------------------------------------------------------

6.5 Unión de Equipos Cliente al Dominio

Los equipos cliente fueron unidos al dominio surconnect.dtj.net mediante el siguiente procedimiento:

1. Configurar el DNS del cliente apuntando al controlador de dominio:
   192.168.1.100

2. Ir a:
   Sistema → Cambiar nombre del equipo (avanzado) → Cambiar

3. Seleccionar:
   Dominio

4. Escribir:
   surconnect.dtj.net

5. Autenticarse con:
   Administrator / SurConnect@2026

6. Reiniciar el equipo.

------------------------------------------------------------

Resultado de la Unión al Dominio

| VM                  | Sistema Operativo      | Estado |
|---------------------|------------------------|---------|
| CLI-W01-Carva       | Windows 10 Pro         | ✅ Unido al dominio SURCONNECT |
| CLI-W01-Tifa        | Windows 11 Enterprise  | ✅ Unido al dominio SURCONNECT |

------------------------------------------------------------

6.6 Validación de Políticas por Rol

Validación con usuario jempleado (empleado normal)

| Acción | Resultado Esperado | Resultado Obtenido |
|--------|--------------------|--------------------|
| Abrir CMD | Bloqueado | ✅ “El administrador ha deshabilitado el símbolo del sistema” |
| Abrir Panel de Control | Bloqueado | ✅ “Esta operación ha sido cancelada” |
| Instalar software | Bloqueado | ✅ Sin permisos de instalación |
| Acceder al portal web | Permitido | ✅ https://dtj.net/ carga correctamente |

------------------------------------------------------------

Validación con usuario csoporte (soporte técnico)

| Acción | Resultado Esperado | Resultado Obtenido |
|--------|--------------------|--------------------|
| Abrir CMD | Permitido | ✅ CMD abre normalmente |
| Acceder a recurso SMB | Permitido | ✅ \\192.168.1.100\Software accesible |
| Abrir Panel de Control | Permitido | ✅ Panel de Control accesible |

------------------------------------------------------------

6.7 Verificación de Aplicación de GPO

Para verificar que las políticas se aplican correctamente en los equipos cliente se puede utilizar el siguiente comando:

gpresult /r

Este comando muestra las GPOs aplicadas tanto al usuario como al equipo.

También se puede utilizar:

gpupdate /force

Este comando fuerza la actualización inmediata de políticas sin necesidad de reiniciar el equipo cliente.