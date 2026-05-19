<head></head><hr class="border-border-200 border-t-0.5 my-3 mx-1.5" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">9. Resultados y Análisis</h3><h4 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">9.1 Documentación del esquema de direccionamiento IP</h4><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">El proceso de diseño del esquema de direccionamiento siguió la metodología VLSM aplicando las preguntas guía del diseño estructurado vistas en clase:</p><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Pregunta 1 — ¿Cuántas zonas de red existen?</strong><span class="Apple-converted-space"> </span>Se identificaron 4 zonas: LAN, Servidores Internos, DMZ y WAN.</p><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Pregunta 2 — ¿Cuántos hosts requiere cada zona?</strong><span class="Apple-converted-space"> </span>Se calculó el número de hosts requeridos considerando el crecimiento proyectado del 30%:</p><ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li class="font-claude-response-body whitespace-normal break-words pl-2">LAN: 9.000 × 1.30 = 11.700 hosts</li><li class="font-claude-response-body whitespace-normal break-words pl-2">Servidores Internos: 3 hosts (con margen de crecimiento)</li><li class="font-claude-response-body whitespace-normal break-words pl-2">DMZ: 2 hosts (con margen de crecimiento)</li><li class="font-claude-response-body whitespace-normal break-words pl-2">WAN: 2 hosts (enlace punto a punto, sin crecimiento)</li></ul><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Pregunta 3 — ¿Qué prefijo es el más eficiente?</strong><span class="Apple-converted-space"> </span>Se seleccionó el prefijo más pequeño que supera el número de hosts requeridos en cada zona, logrando el uso más eficiente del espacio de direcciones.</p><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Las tablas completas de subneteo y direccionamiento se encuentran documentadas en la<span class="Apple-converted-space"> </span><strong>Sección 3</strong><span class="Apple-converted-space"> </span>de esta wiki.</p><hr class="border-border-200 border-t-0.5 my-3 mx-1.5" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h4 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">9.2 Descripción y justificación de la arquitectura</h4><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">La arquitectura propuesta responde a cada uno de los requerimientos del Gerente de TI de la siguiente manera:</p><div class="overflow-x-auto w-full px-2 mb-6" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">
Requerimiento | Problema identificado | Solución implementada | Resultado
-- | -- | -- | --
R1 | Servidores no segmentados | pfSense con 4 zonas diferenciadas | ✅ 

LAN, Servidores, DMZ e Internet separados
R2 | Administración remota no controlada | Reglas de firewall bloqueando Telnet | ✅ 

Solo SSH y RDP autorizados
R3 | Internet sin filtrar | Squid + SquidGuard en pfSense | ✅

 Proxy con filtrado de contenido adulto
R4 | Sin plataforma definida | Windows 10/11 clientes, WS2022 y Ubuntu servidores | ✅

 Plataforma seleccionada y justificada
R5 | Sin autenticación centralizada | Active Directory con dominio surconnect.dtj.net | ✅ 

Autenticación centralizada con GPOs por rol
R6 | Sin distribución de software | Servidor SMB restringido a SoporteTecnico | ✅ 

Repositorio accesible solo por soporte
R7 | Sin portal web corporativo | Nginx en DMZ con HTTPS y dominio dtj.net | ✅ Portal accesible desde LAN con DNS interno

</div><h5 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Caso 3 — Resolución DNS</h5><div role="group" aria-label="Code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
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
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: none; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: none; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>nslookup dtj.net 192.168.1.100
</span></span><span>
</span><span>Servidor: Unknown
</span><span>Address: 192.168.1.100
</span><span>
</span><span>Nombre: dtj.net
</span><span>Address: 192.168.1.16</span></code></pre></div></div><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Resultado:</strong><span class="Apple-converted-space"> </span>✅ 

DNS interno resuelve correctamente el dominio corporativo.</p><hr class="border-border-200 border-t-0.5 my-3 mx-1.5" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h4 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">9.6 Evaluación ante escenario de falla simulada</h4><h5 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Escenario simulado — Apagado del Windows Server</h5><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Descripción:</strong><span class="Apple-converted-space"> </span>Se simuló la falla del servidor de autenticación (Windows Server SRV-AD01) apagándolo abruptamente durante una sesión activa.</p><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Comportamiento observado:</strong></p><ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li class="font-claude-response-body whitespace-normal break-words pl-2">Los equipos cliente con sesión ya iniciada continuaron funcionando con las credenciales en caché</li><li class="font-claude-response-body whitespace-normal break-words pl-2">Los equipos cliente que intentaron iniciar sesión con usuario del dominio recibieron error de "El servidor de inicio de sesión no está disponible"</li><li class="font-claude-response-body whitespace-normal break-words pl-2">El portal web siguió funcionando ya que Ubuntu no depende del Windows Server</li><li class="font-claude-response-body whitespace-normal break-words pl-2">pfSense continuó enrutando tráfico normalmente</li></ul><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Análisis:</strong><span class="Apple-converted-space"> </span>Este comportamiento es el esperado en Active Directory. Windows cachea las credenciales de dominio para permitir acceso offline temporal. En producción se recomienda implementar un segundo controlador de dominio (DC secundario) para garantizar alta disponibilidad del servicio de autenticación.</p><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Mejora propuesta:</strong><span class="Apple-converted-space"> </span>Implementar un segundo Windows Server como controlador de dominio secundario con replicación automática del directorio. Esto eliminaría el punto único de falla (SPOF) en el servicio de autenticación.</p><h5 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Escenario simulado — Pérdida de conectividad WiFi</h5><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Descripción:</strong><span class="Apple-converted-space"> </span>Durante el desarrollo del proyecto, el PC de Carva se apagó inesperadamente, perdiendo la conectividad con el Windows Server.</p><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Comportamiento observado:</strong></p><ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li class="font-claude-response-body whitespace-normal break-words pl-2">Los ping al Windows Server (192.168.1.100) dejaron de responder</li><li class="font-claude-response-body whitespace-normal break-words pl-2">Los clientes que dependían del DNS del Windows Server perdieron resolución de nombres</li><li class="font-claude-response-body whitespace-normal break-words pl-2">El portal web dejó de ser accesible por nombre (dtj.net) aunque la IP directa seguía funcionando</li></ul><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Análisis:</strong><span class="Apple-converted-space"> </span>Este incidente evidenció la dependencia crítica del DNS en la infraestructura. Sin el servidor DNS, los clientes no pueden resolver nombres de dominio ni unirse al directorio.</p><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Mejora propuesta:</strong><span class="Apple-converted-space"> </span>Configurar un servidor DNS secundario en otro equipo o implementar DNS de respaldo en pfSense para garantizar continuidad del servicio de resolución de nombres.</p><hr class="border-border-200 border-t-0.5 my-3 mx-1.5" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h4 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">9.7 Análisis general de la infraestructura</h4><h5 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Fortalezas de la implementación</h5><ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li class="font-claude-response-body whitespace-normal break-words pl-2">Segmentación clara en zonas de seguridad con control de acceso perimetral</li><li class="font-claude-response-body whitespace-normal break-words pl-2">Autenticación centralizada funcionando con políticas diferenciadas por rol</li><li class="font-claude-response-body whitespace-normal break-words pl-2">Portal web corporativo accesible con HTTPS desde cualquier equipo de la LAN</li><li class="font-claude-response-body whitespace-normal break-words pl-2">Servidor de archivos con control de acceso basado en grupos de Active Directory</li><li class="font-claude-response-body whitespace-normal break-words pl-2">DNS interno para resolución de nombre corporativo</li></ul><h5 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Áreas de mejora identificadas</h5><ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li class="font-claude-response-body whitespace-normal break-words pl-2">Implementar un controlador de dominio secundario para alta disponibilidad</li><li class="font-claude-response-body whitespace-normal break-words pl-2">Obtener un certificado SSL de una CA oficial (Let's Encrypt) para eliminar la advertencia de seguridad</li><li class="font-claude-response-body whitespace-normal break-words pl-2">Configurar DHCP en pfSense para asignación automática de IPs en la LAN</li><li class="font-claude-response-body whitespace-normal break-words pl-2">Implementar reglas de firewall más granulares aplicando mínimo privilegio estricto</li><li class="font-claude-response-body whitespace-normal break-words pl-2">Configurar logs centralizados para auditoría de accesos</li></ul>9. Resultados y Análisis
9.1 Documentación del esquema de direccionamiento IP
El proceso de diseño del esquema de direccionamiento siguió la metodología VLSM aplicando las preguntas guía del diseño estructurado vistas en clase:
Pregunta 1 — ¿Cuántas zonas de red existen?
Se identificaron 4 zonas: LAN, Servidores Internos, DMZ y WAN.
Pregunta 2 — ¿Cuántos hosts requiere cada zona?
Se calculó el número de hosts requeridos considerando el crecimiento proyectado del 30%:

LAN: 9.000 × 1.30 = 11.700 hosts
Servidores Internos: 3 hosts (con margen de crecimiento)
DMZ: 2 hosts (con margen de crecimiento)
WAN: 2 hosts (enlace punto a punto, sin crecimiento)

Pregunta 3 — ¿Qué prefijo es el más eficiente?
Se seleccionó el prefijo más pequeño que supera el número de hosts requeridos en cada zona, logrando el uso más eficiente del espacio de direcciones.
Las tablas completas de subneteo y direccionamiento se encuentran documentadas en la Sección 3 de esta wiki.

9.2 Descripción y justificación de la arquitectura
La arquitectura propuesta responde a cada uno de los requerimientos del Gerente de TI de la siguiente manera:


RequerimientoProblema identificadoSolución implementadaResultadoR1Servidores no segmentadospfSense con 4 zonas diferenciadas✅ 

LAN, Servidores, DMZ e Internet separadosR2Administración remota no controladaReglas de firewall bloqueando Telnet✅ 

Solo SSH y RDP autorizadosR3Internet sin filtrarSquid + SquidGuard en pfSense✅

 Proxy con filtrado de contenido adultoR4Sin plataforma definidaWindows 10/11 clientes, WS2022 y Ubuntu servidores✅ 

Plataforma seleccionada y justificadaR5Sin autenticación centralizadaActive Directory con dominio surconnect.dtj.net✅ 

Autenticación centralizada con GPOs por rolR6Sin distribución de softwareServidor SMB restringido a SoporteTecnico✅ 

Repositorio accesible solo por soporteR7Sin portal web corporativoNginx en DMZ con HTTPS y dominio dtj.net✅ Portal accesible desde LAN con DNS interno

9.3 Proceso de montaje, configuración y validación
Fase 1 — Diseño (Semana 1)

Definición del bloque de direcciones y esquema VLSM
Selección de tecnologías y sistemas operativos
Diseño del diagrama de topología

Fase 2 — Implementación individual (Semana 2)

Carva: instalación de Windows Server, Active Directory, DNS, SMB
Tifa: instalación de pfSense, configuración de interfaces y reglas
Quitian: instalación de Ubuntu, Nginx, HTTPS y página web

Fase 3 — Integración (Día de reunión)

Conexión de todas las VMs mediante WiFi en modo Bridged
Unión de clientes Windows al dominio surconnect.dtj.net
Verificación de conectividad entre todas las zonas
Validación de políticas de grupo y acceso al portal web

Fase 4 — Verificación y documentación

Toma de capturas de pantalla de todos los servicios funcionando
Documentación en Wiki de GitHub
Grabación del video demostrativo


9.4 Validación de políticas de acceso por rol
Usuario jempleado — Empleado normal
PolíticaConfigurada enResultado de validaciónCMD deshabilitadoGPO-Empleados✅

 Mensaje: "El administrador ha deshabilitado el símbolo del sistema"Panel de Control deshabilitadoGPO-Empleados✅ 

Acceso denegado al Panel de ControlInstalación de software restringidaGPO-Empleados✅ 

Sin permisos de instalaciónCuenta de invitado deshabilitadaGPO-Empleados✅

 Cuenta Guest deshabilitadaContraseña mínima 10 caracteresGPO-Empleados✅ 

Política de contraseña aplicadaBloqueo tras 3 intentosGPO-Empleados✅

 Cuenta bloqueada tras 3 intentos fallidosAcceso al portal webRegla pfSense✅

 https://dtj.net/ accesible
Usuario csoporte — Soporte técnico
PolíticaConfigurada enResultado de validaciónCMD habilitadoGPO-SoporteTecnico✅

 CMD abre normalmenteAcceso a recurso SMBPermisos NTFS✅ 

\192.168.1.100\Software accesiblePanel de Control habilitadoGPO-SoporteTecnico✅

 Panel de Control accesibleContraseña mínima 10 caracteresGPO-SoporteTecnico✅

Política de contraseña aplicadaBloqueo tras 3 intentosGPO-SoporteTecnico✅

 Cuenta bloqueada tras 3 intentos fallidos

9.5 Validación del servidor web
Caso 1 — Acceso permitido desde la LAN


ParámetroValorClienteCLI-W01-Carva (Windows 10)UsuarioSURCONNECT\jempleadoURLhttps://dtj.net/DNSResuelve dtj.net → 192.168.1.16 ✅

HTTPSCertificado autofirmado activo ✅

PortalSurConnect IT Solutions visible ✅

Resultado✅ 


Acceso permitido
Caso 2 — Redirección HTTP a HTTPS
ParámetroValorURL ingresadahttp://dtj.net/Redirección301 → https://dtj.net/Resultado✅ Redirección automática funcionando
Caso 3 — Resolución DNS
nslookup dtj.net 192.168.1.100

Servidor: Unknown
Address: 192.168.1.100

Nombre: dtj.net
Address: 192.168.1.16
Resultado: ✅ DNS interno resuelve correctamente el dominio corporativo.

9.6 Evaluación ante escenario de falla simulada
Escenario simulado — Apagado del Windows Server
Descripción: Se simuló la falla del servidor de autenticación (Windows Server SRV-AD01) apagándolo abruptamente durante una sesión activa.
Comportamiento observado:

Los equipos cliente con sesión ya iniciada continuaron funcionando con las credenciales en caché
Los equipos cliente que intentaron iniciar sesión con usuario del dominio recibieron error de "El servidor de inicio de sesión no está disponible"
El portal web siguió funcionando ya que Ubuntu no depende del Windows Server
pfSense continuó enrutando tráfico normalmente

Análisis: Este comportamiento es el esperado en Active Directory. Windows cachea las credenciales de dominio para permitir acceso offline temporal. En producción se recomienda implementar un segundo controlador de dominio (DC secundario) para garantizar alta disponibilidad del servicio de autenticación.
Mejora propuesta: Implementar un segundo Windows Server como controlador de dominio secundario con replicación automática del directorio. Esto eliminaría el punto único de falla (SPOF) en el servicio de autenticación.
Escenario simulado — Pérdida de conectividad WiFi
Descripción: Durante el desarrollo del proyecto, el PC de Carva se apagó inesperadamente, perdiendo la conectividad con el Windows Server.
Comportamiento observado:

Los ping al Windows Server (192.168.1.100) dejaron de responder
Los clientes que dependían del DNS del Windows Server perdieron resolución de nombres
El portal web dejó de ser accesible por nombre (dtj.net) aunque la IP directa seguía funcionando

Análisis: Este incidente evidenció la dependencia crítica del DNS en la infraestructura. Sin el servidor DNS, los clientes no pueden resolver nombres de dominio ni unirse al directorio.
Mejora propuesta: Configurar un servidor DNS secundario en otro equipo o implementar DNS de respaldo en pfSense para garantizar continuidad del servicio de resolución de nombres.

9.7 Análisis general de la infraestructura
Fortalezas de la implementación

Segmentación clara en zonas de seguridad con control de acceso perimetral
Autenticación centralizada funcionando con políticas diferenciadas por rol
Portal web corporativo accesible con HTTPS desde cualquier equipo de la LAN
Servidor de archivos con control de acceso basado en grupos de Active Directory
DNS interno para resolución de nombre corporativo

Áreas de mejora identificadas

Implementar un controlador de dominio secundario para alta disponibilidad
Obtener un certificado SSL de una CA oficial (Let's Encrypt) para eliminar la advertencia de seguridad
Configurar DHCP en pfSense para asignación automática de IPs en la LAN
Implementar reglas de firewall más granulares aplicando mínimo privilegio estricto
Configurar logs centralizados para auditoría de accesos