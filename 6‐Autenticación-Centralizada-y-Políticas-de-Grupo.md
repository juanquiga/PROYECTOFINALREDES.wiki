<head></head><hr class="border-border-200 border-t-0.5 my-3 mx-1.5" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">6. Autenticación Centralizada y Políticas de Grupo</h3><h4 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">6.1 Servicio de directorio implementado</h4><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Se implementó<span class="Apple-converted-space"> </span><strong>Active Directory Domain Services (AD DS)</strong><span class="Apple-converted-space"> </span>en el servidor Windows Server 2022 (SRV-AD01) como solución de autenticación centralizada para todos los equipos cliente de la organización. Active Directory fue seleccionado sobre alternativas como OpenLDAP por las siguientes razones:</p><ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li class="font-claude-response-body whitespace-normal break-words pl-2">Las políticas de grupo (GPO) requeridas en el enunciado están diseñadas nativamente para entornos Windows</li><li class="font-claude-response-body whitespace-normal break-words pl-2">Los equipos cliente Windows se unen al dominio sin software adicional</li><li class="font-claude-response-body whitespace-normal break-words pl-2">La interfaz gráfica de administración (ADUC y GPMC) facilita la gestión y verificación de configuraciones</li><li class="font-claude-response-body whitespace-normal break-words pl-2">Es el estándar de la industria para autenticación centralizada en entornos empresariales Windows</li></ul><h4 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">6.2 Dominio configurado</h4><div class="overflow-x-auto w-full px-2 mb-6" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">
Parámetro | Valor
-- | --
Nombre del dominio | surconnect.dtj.net
Nombre NetBIOS | SURCONNECT
Nivel funcional del bosque | Windows Server 2016
Controlador de dominio | SRV-AD01
IP del controlador | 192.168.1.100

</div><h4 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">6.7 Verificación de aplicación de GPO</h4><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Para verificar que las políticas se aplican correctamente en los equipos cliente, se puede usar el comando:</p><div role="group" aria-label="Code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: none; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: none; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>gpresult /r</span></span></code></pre></div></div><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Este comando muestra las GPOs aplicadas al usuario y al equipo. También se puede usar:</p><div role="group" aria-label="Code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: none; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: none; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>gpupdate /force</span></span></code></pre></div></div><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Para forzar la actualización de políticas en el cliente sin necesidad de reiniciar.</p>6. Autenticación Centralizada y Políticas de Grupo
6.1 Servicio de directorio implementado
Se implementó Active Directory Domain Services (AD DS) en el servidor Windows Server 2022 (SRV-AD01) como solución de autenticación centralizada para todos los equipos cliente de la organización. Active Directory fue seleccionado sobre alternativas como OpenLDAP por las siguientes razones:

Las políticas de grupo (GPO) requeridas en el enunciado están diseñadas nativamente para entornos Windows
Los equipos cliente Windows se unen al dominio sin software adicional
La interfaz gráfica de administración (ADUC y GPMC) facilita la gestión y verificación de configuraciones
Es el estándar de la industria para autenticación centralizada en entornos empresariales Windows

6.2 Dominio configurado


ParámetroValorNombre del dominiosurconnect.dtj.netNombre NetBIOSSURCONNECTNivel funcional del bosqueWindows Server 2016Controlador de dominioSRV-AD01IP del controlador192.168.1.100
6.3 Estructura organizativa (OUs)


Se crearon dos Unidades Organizativas (OUs) para organizar los usuarios según su rol dentro de la empresa:
surconnect.dtj.net
├── Empleados
│   ├── Grupo: Empleados
│   └── Usuario: jempleado (Juan Empleado)
└── SoporteTecnico
    ├── Grupo: SoporteTecnico
    └── Usuario: csoporte (Carlos Soporte)
Grupos creados
GrupoOUTipoÁmbitoDescripciónEmpleadosEmpleadosSecurityGlobalUsuarios normales de la organizaciónSoporteTecnicoSoporteTecnicoSecurityGlobalAnalistas de soporte técnico
Usuarios creados
UsuarioNombre completoOUGrupoContraseñajempleadoJuan EmpleadoEmpleadosEmpleadosSurConnect@2026csoporteCarlos SoporteSoporteTecnicoSoporteTecnicoSurConnect@2026
6.4 Políticas de grupo (GPO) implementadas
Se crearon dos GPOs vinculadas a cada OU para aplicar políticas diferenciadas según el rol del usuario.
GPO-Empleados (vinculada a OU Empleados)
Esta GPO aplica restricciones para los usuarios normales de la organización.
Políticas de User Configuration:


PolíticaRutaValorDescripciónProhibit access to Control PanelUser Config → Policies → Admin Templates → Control PanelEnabledDeshabilita el Panel de ControlPrevent access to the command promptUser Config → Policies → Admin Templates → SystemEnabledDeshabilita el CMDSoftware Restriction PoliciesUser Config → Policies → Windows Settings → Security SettingsAll users except local adminsRestringe instalación de software
Políticas de Computer Configuration:


PolíticaRutaValorDescripciónMinimum password lengthComputer Config → Policies → Windows Settings → Security Settings → Account Policies → Password Policy10 caracteresLongitud mínima de contraseñaPassword must meet complexity requirementsComputer Config → Policies → Windows Settings → Security Settings → Account Policies → Password PolicyEnabledRequiere mayúsculas, minúsculas, números y caracteres especialesAccount lockout thresholdComputer Config → Policies → Windows Settings → Security Settings → Account Policies → Account Lockout Policy3 intentosBloquea cuenta tras 3 intentos fallidosAccount lockout durationComputer Config → Policies → Windows Settings → Security Settings → Account Policies → Account Lockout Policy30 minutosDuración del bloqueoReset account lockout counter afterComputer Config → Policies → Windows Settings → Security Settings → Account Policies → Account Lockout Policy30 minutosTiempo para resetear contadorGuest account statusComputer Config → Policies → Windows Settings → Security Settings → Local Policies → Security OptionsDisabledDeshabilita cuenta de invitado
GPO-SoporteTecnico (vinculada a OU SoporteTecnico)
Esta GPO aplica únicamente las políticas base de seguridad para los analistas de soporte técnico, sin las restricciones de CMD y Panel de Control.
Políticas de Computer Configuration:


PolíticaValorDescripciónMinimum password length10 caracteresLongitud mínima de contraseñaPassword must meet complexity requirementsEnabledComplejidad de contraseñaAccount lockout threshold3 intentosBloqueo tras 3 intentos fallidosAccount lockout duration30 minutosDuración del bloqueoGuest account statusDisabledDeshabilita cuenta de invitado
Diferencia clave entre GPOs:


Restricciónjempleado (Empleados)csoporte (SoporteTecnico)Panel de Control❌

 Bloqueado✅ 

PermitidoCMD❌ 

Bloqueado✅

 PermitidoInstalación de software❌ 

Bloqueada✅ 

PermitidaComplejidad de contraseña✅ 

Requerida✅ 

RequeridaBloqueo tras 3 intentos✅ 

Activo✅

 ActivoCuenta de invitado❌

 Deshabilitada❌ 

Deshabilitada
6.5 Unión de equipos cliente al dominio
Los dos equipos cliente fueron unidos al dominio surconnect.dtj.net siguiendo el mismo procedimiento:

Configurar el DNS del cliente apuntando al controlador de dominio (192.168.1.100)
Ir a Sistema → Cambiar el nombre del equipo (avanzado) → Cambiar
Seleccionar Dominio y escribir surconnect.dtj.net
Autenticarse con Administrator / SurConnect@2026
Reiniciar el equipo

Resultado:
VMSistemaEstadoCLI-W01-CarvaWindows 10 Pro✅ 


Unido al dominio SURCONNECTCLI-W01 TifaWindows 11 Enterprise✅ 


Unido al dominio SURCONNECT
6.6 Validación de políticas por rol
Validación con usuario jempleado (empleado normal)
AcciónResultado esperadoResultado obtenidoAbrir CMDBloqueado✅ 


"El administrador ha deshabilitado el símbolo del sistema"Abrir Panel de ControlBloqueado✅ 


"Esta operación ha sido cancelada"Instalar softwareBloqueado✅ 


Sin permisos de instalaciónAcceder al portal webPermitido✅


 https://dtj.net/ carga correctamente
Validación con usuario csoporte (soporte técnico)
AcciónResultado esperadoResultado obtenidoAbrir CMDPermitido✅


 CMD abre normalmenteAcceder a recurso SMBPermitido✅ 


\192.168.1.100\Software accesibleAbrir Panel de ControlPermitido✅


 Panel de Control accesible
6.7 Verificación de aplicación de GPO
Para verificar que las políticas se aplican correctamente en los equipos cliente, se puede usar el comando:
gpresult /r
Este comando muestra las GPOs aplicadas al usuario y al equipo. También se puede usar:
gpupdate /force
Para forzar la actualización de políticas en el cliente sin necesidad de reiniciar.