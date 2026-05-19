<head></head><hr class="border-border-200 border-t-0.5 my-3 mx-1.5" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">8. Servidor Web Corporativo (DMZ)</h3><h4 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">8.1 Justificación de la ubicación en la DMZ</h4><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">El servidor web fue ubicado en la<span class="Apple-converted-space"> </span><strong>zona DMZ (OPT2)</strong><span class="Apple-converted-space"> </span>por las siguientes razones de seguridad:</p><ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li class="font-claude-response-body whitespace-normal break-words pl-2">La DMZ es la zona diseñada para alojar servicios que deben ser accesibles desde la LAN de forma controlada</li><li class="font-claude-response-body whitespace-normal break-words pl-2">Al estar separado de la zona de servidores internos, si el servidor web fuera comprometido, el atacante no tendría acceso directo a Active Directory ni al servidor de archivos</li><li class="font-claude-response-body whitespace-normal break-words pl-2">pfSense controla el tráfico entre la LAN y la DMZ, aplicando el principio de mínimo privilegio</li><li class="font-claude-response-body whitespace-normal break-words pl-2">Esta arquitectura responde directamente al requerimiento R7 del proyecto</li></ul><h4 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">8.2 Tecnología seleccionada — Nginx</h4><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Se seleccionó<span class="Apple-converted-space"> </span><strong>Nginx</strong><span class="Apple-converted-space"> </span>como servidor web por las siguientes razones:</p><ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li class="font-claude-response-body whitespace-normal break-words pl-2">Es un servidor web de alto rendimiento ampliamente usado en producción</li><li class="font-claude-response-body whitespace-normal break-words pl-2">Consume menos recursos que Apache en condiciones de alta concurrencia</li><li class="font-claude-response-body whitespace-normal break-words pl-2">Tiene configuración más simple para HTTPS con certificados SSL</li><li class="font-claude-response-body whitespace-normal break-words pl-2">Es preinstalado en el sistema Ubuntu de Quitian y estaba funcionando al momento de la instalación</li><li class="font-claude-response-body whitespace-normal break-words pl-2">Soporta redirección automática de HTTP a HTTPS de forma nativa</li></ul><h4 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">8.3 Configuración del servidor Nginx</h4><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">El servidor Nginx fue configurado para servir el portal corporativo con HTTPS. El archivo de configuración principal se encuentra en:</p><div role="group" aria-label="Code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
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
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: none; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: none; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>/etc/nginx/sites-available/default</span></span></code></pre></div></div><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Contenido del archivo de configuración:</strong></p><div role="group" aria-label="nginx code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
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
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">nginx</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: none; font-family: var(--font-mono);"><code class="language-nginx" style="color: rgb(234, 236, 240); background: none; font-family: var(--font-mono); white-space: pre;"><span><span class="token token directive" style="color: rgb(204, 123, 244);">server</span><span> </span><span class="token token" style="color: rgb(211, 215, 222);">{</span><span>
</span></span><span><span>    </span><span class="token token directive" style="color: rgb(204, 123, 244);">listen</span><span class="token token directive"> </span><span class="token token directive" style="color: rgb(94, 237, 237);">80</span><span class="token token" style="color: rgb(211, 215, 222);">;</span><span>
</span></span><span><span>    </span><span class="token token directive" style="color: rgb(204, 123, 244);">return</span><span class="token token directive"> </span><span class="token token directive" style="color: rgb(94, 237, 237);">301</span><span class="token token directive"> https://</span><span class="token token directive" style="color: rgb(251, 173, 96);">$host</span><span class="token token directive" style="color: rgb(251, 173, 96);">$request_uri</span><span class="token token" style="color: rgb(211, 215, 222);">;</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(211, 215, 222);">}</span><span>
</span></span><span>
</span><span><span></span><span class="token token directive" style="color: rgb(204, 123, 244);">server</span><span> </span><span class="token token" style="color: rgb(211, 215, 222);">{</span><span>
</span></span><span><span>    </span><span class="token token directive" style="color: rgb(204, 123, 244);">listen</span><span class="token token directive"> </span><span class="token token directive" style="color: rgb(94, 237, 237);">443</span><span class="token token directive"> ssl</span><span class="token token" style="color: rgb(211, 215, 222);">;</span><span>
</span></span><span><span>    </span><span class="token token directive" style="color: rgb(204, 123, 244);">server_name</span><span class="token token directive"> dtj.net</span><span class="token token" style="color: rgb(211, 215, 222);">;</span><span>
</span></span><span>
</span><span><span>    </span><span class="token token directive" style="color: rgb(204, 123, 244);">ssl_certificate</span><span class="token token directive"> /etc/ssl/certs/surconnect.crt</span><span class="token token" style="color: rgb(211, 215, 222);">;</span><span>
</span></span><span><span>    </span><span class="token token directive" style="color: rgb(204, 123, 244);">ssl_certificate_key</span><span class="token token directive"> /etc/ssl/private/surconnect.key</span><span class="token token" style="color: rgb(211, 215, 222);">;</span><span>
</span></span><span>
</span><span><span>    </span><span class="token token directive" style="color: rgb(204, 123, 244);">root</span><span class="token token directive"> /var/www/html</span><span class="token token" style="color: rgb(211, 215, 222);">;</span><span>
</span></span><span><span>    </span><span class="token token directive" style="color: rgb(204, 123, 244);">index</span><span class="token token directive"> index.html</span><span class="token token" style="color: rgb(211, 215, 222);">;</span><span>
</span></span><span>
</span><span><span>    </span><span class="token token directive" style="color: rgb(204, 123, 244);">location</span><span class="token token directive"> /</span><span> </span><span class="token token" style="color: rgb(211, 215, 222);">{</span><span>
</span></span><span><span>        </span><span class="token token directive" style="color: rgb(204, 123, 244);">try_files</span><span class="token token directive"> </span><span class="token token directive" style="color: rgb(251, 173, 96);">$uri</span><span class="token token directive"> </span><span class="token token directive" style="color: rgb(251, 173, 96);">$uri</span><span class="token token directive">/ =404</span><span class="token token" style="color: rgb(211, 215, 222);">;</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(211, 215, 222);">}</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(211, 215, 222);">}</span></span></code></pre></div></div><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Descripción de la configuración:</strong></p><ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li class="font-claude-response-body whitespace-normal break-words pl-2">El primer bloque<span class="Apple-converted-space"> </span><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">server</code><span class="Apple-converted-space"> </span>escucha en el puerto 80 (HTTP) y redirige automáticamente todas las peticiones a HTTPS (301 Moved Permanently)</li><li class="font-claude-response-body whitespace-normal break-words pl-2">El segundo bloque<span class="Apple-converted-space"> </span><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">server</code><span class="Apple-converted-space"> </span>escucha en el puerto 443 (HTTPS) y sirve el contenido desde<span class="Apple-converted-space"> </span><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">/var/www/html</code></li><li class="font-claude-response-body whitespace-normal break-words pl-2">La directiva<span class="Apple-converted-space"> </span><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">ssl_certificate</code><span class="Apple-converted-space"> </span>apunta al certificado autofirmado generado con OpenSSL</li><li class="font-claude-response-body whitespace-normal break-words pl-2">El<span class="Apple-converted-space"> </span><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">server_name</code><span class="Apple-converted-space"> </span>está configurado como<span class="Apple-converted-space"> </span><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">dtj.net</code><span class="Apple-converted-space"> </span>para responder a las peticiones del dominio corporativo</li></ul><h4 class="text-text-100 mt-2 -mb-1 text-base font-bold" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">8.4 Certificado SSL autofirmado</h4><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Se generó un certificado SSL autofirmado con OpenSSL para habilitar HTTPS en el servidor web. El certificado fue creado con el siguiente comando:</p><div role="group" aria-label="bash code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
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
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">bash</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: none; font-family: var(--font-mono);"><code class="language-bash" style="color: rgb(234, 236, 240); background: none; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(112, 184, 255);">sudo</span><span> openssl req -x509 -nodes -days </span><span class="token token" style="color: rgb(94, 237, 237);">365</span><span> -newkey rsa:2048 </span><span class="token token" style="color: rgb(211, 215, 222);">\</span><span>
</span></span><span><span>-keyout /etc/ssl/private/surconnect.key </span><span class="token token" style="color: rgb(211, 215, 222);">\</span><span>
</span></span><span>-out /etc/ssl/certs/surconnect.crt</span></code></pre></div></div><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Parámetros del certificado:</strong></p><div class="overflow-x-auto w-full px-2 mb-6" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">
Campo | Valor
-- | --
Country Name | CO
State | Cundinamarca
Locality | Bogota
Organization | SurConnect IT Solutions
Organizational Unit | DTJ
Common Name | dtj.net
Validez | 365 días
Algoritmo | RSA 2048 bits

</div>8. Servidor Web Corporativo (DMZ)
8.1 Justificación de la ubicación en la DMZ
El servidor web fue ubicado en la zona DMZ (OPT2) por las siguientes razones de seguridad:

La DMZ es la zona diseñada para alojar servicios que deben ser accesibles desde la LAN de forma controlada
Al estar separado de la zona de servidores internos, si el servidor web fuera comprometido, el atacante no tendría acceso directo a Active Directory ni al servidor de archivos
pfSense controla el tráfico entre la LAN y la DMZ, aplicando el principio de mínimo privilegio
Esta arquitectura responde directamente al requerimiento R7 del proyecto

8.2 Tecnología seleccionada — Nginx
Se seleccionó Nginx como servidor web por las siguientes razones:

Es un servidor web de alto rendimiento ampliamente usado en producción
Consume menos recursos que Apache en condiciones de alta concurrencia
Tiene configuración más simple para HTTPS con certificados SSL
Es preinstalado en el sistema Ubuntu de Quitian y estaba funcionando al momento de la instalación
Soporta redirección automática de HTTP a HTTPS de forma nativa

8.3 Configuración del servidor Nginx
El servidor Nginx fue configurado para servir el portal corporativo con HTTPS. El archivo de configuración principal se encuentra en:
/etc/nginx/sites-available/default
Contenido del archivo de configuración:
nginxserver {
    listen 80;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name dtj.net;

    ssl_certificate /etc/ssl/certs/surconnect.crt;
    ssl_certificate_key /etc/ssl/private/surconnect.key;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
Descripción de la configuración:

El primer bloque server escucha en el puerto 80 (HTTP) y redirige automáticamente todas las peticiones a HTTPS (301 Moved Permanently)
El segundo bloque server escucha en el puerto 443 (HTTPS) y sirve el contenido desde /var/www/html
La directiva ssl_certificate apunta al certificado autofirmado generado con OpenSSL
El server_name está configurado como dtj.net para responder a las peticiones del dominio corporativo

8.4 Certificado SSL autofirmado
Se generó un certificado SSL autofirmado con OpenSSL para habilitar HTTPS en el servidor web. El certificado fue creado con el siguiente comando:
bashsudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout /etc/ssl/private/surconnect.key \
-out /etc/ssl/certs/surconnect.crt
Parámetros del certificado:
CampoValorCountry NameCOStateCundinamarcaLocalityBogotaOrganizationSurConnect IT SolutionsOrganizational UnitDTJCommon Namedtj.netValidez365 díasAlgoritmoRSA 2048 bits
Nota sobre el certificado autofirmado: En un entorno de producción se utilizaría un certificado emitido por una Autoridad Certificadora (CA) oficial como Let's Encrypt, DigiCert o similar. El certificado autofirmado genera una advertencia de seguridad en el navegador ("No seguro") porque no está validado por una CA de confianza, pero garantiza igualmente el cifrado del tráfico entre el cliente y el servidor.
8.5 Portal corporativo — Página web
Se desarrolló una página web personalizada para el portal corporativo de SurConnect IT Solutions ubicada en:
/var/www/html/index.html
Contenido del portal:
html<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>SurConnect IT Solutions</title>
    <style>
        body { font-family: Arial, sans-serif; background-color: #0a1628; 
               color: white; text-align: center; padding: 50px; }
        h1 { color: #00aaff; font-size: 48px; }
        h2 { color: #ffffff; font-size: 24px; }
        p { font-size: 18px; color: #cccccc; }
        .logo { font-size: 80px; }
    </style>
</head>
<body>
    <div class="logo">🌐</div>
    <h1>SurConnect IT Solutions</h1>
    <h2>Portal Corporativo</h2>
    <p>Bienvenido al portal interno de SurConnect IT Solutions.</p>
    <p>Servicios de outsourcing de TI | Ciberseguridad | Infraestructura</p>
    <p>Colombia | Sudamérica</p>
    <br>
    <p><b>Equipo DTJ</b></p>
</body>
</html>
8.6 Configuración del DNS interno
Para que los equipos de la LAN puedan acceder al portal usando el nombre de dominio dtj.net en lugar de la IP, se configuró el servidor DNS en Windows Server 2022.
Zona DNS creada:
ParámetroValorTipo de zonaPrimary ZoneNombre de zonadtj.netActualizaciones dinámicasAllow only secure dynamic updates
Registros DNS creados:
TipoNombreIPDescripciónA@ (dtj.net)192.168.1.16Registro raíz del dominioAwww192.168.1.16Subdominio www
Verificación de resolución DNS:
C:\Users\Administrator> nslookup dtj.net

Servidor: Unknown
Address: 192.168.1.100

Nombre: dtj.net
Address: 192.168.1.16
8.7 Validación del acceso al portal
Acceso desde la LAN
Desde el cliente Windows 10 (CLI-W01-Carva) con sesión de SURCONNECT\jempleado:

Se abrió Microsoft Edge
Se escribió https://dtj.net/ en la barra de direcciones
El DNS interno resolvió dtj.net → 192.168.1.16
Nginx sirvió el portal corporativo sobre HTTPS

Resultado: ✅ Portal de SurConnect IT Solutions visible correctamente con HTTPS activo.
Redirección HTTP a HTTPS
Al intentar acceder mediante HTTP:
http://dtj.net → 301 Redirect → https://dtj.net
Resultado: ✅ La redirección automática de HTTP a HTTPS funciona correctamente.
8.8 Comandos de verificación en Ubuntu
bash# Verificar estado de Nginx
sudo systemctl status nginx

# Verificar que Nginx escucha en puertos 80 y 443
sudo ss -tlnp | grep nginx

# Verificar el certificado SSL
sudo openssl x509 -in /etc/ssl/certs/surconnect.crt -text -noout

# Probar acceso local al portal
curl -k https://localhost
8.9 Análisis por capa del modelo TCP/IP
AspectoCapaDescripciónTransporte HTTP/HTTPSTransporte (L4)TCP puertos 80 y 443Resolución de nombreAplicación (L7)DNS interno resuelve dtj.net → IPCifrado del tráficoAplicación (L7)TLS 1.2/1.3 con certificado RSA 2048 bitsRedirección HTTP→HTTPSAplicación (L7)Nginx devuelve código 301Segmentación en DMZRed (L3)pfSense separa DMZ de LAN y servidores internos