# Problemas frecuentes

Busca el síntoma; la última columna dice dónde ampliar.

## Despliegue y acceso

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| El contenedor `plunk` tarda en estar healthy | Aplica migraciones de la base de datos al arrancar (el healthcheck da 90 s de margen) | Espera y lee el log; si falla, el error de Prisma/Postgres sale ahí |
| 404 de Traefik en el panel o la API | El dominio en Dokploy apunta a otro servicio o puerto, o se añadió sin redesplegar | Panel y API → servicio `plunk`, puerto 80 (files no va en Dokploy: lo sirve el bucket); HTTPS + Let's Encrypt; despliega de nuevo |
| Bucle de redirecciones con Cloudflare | Modo SSL/TLS "Flexible" | Ponlo en Full o Full (strict) (dns.md §2) |
| El dominio de seguimiento da error de certificado | Subdominio de dos niveles (`click.news.example.com`), que el certificado gratuito de Cloudflare no cubre, o registro con nube gris | Usa `click.example.com` con nube naranja y modo SSL/TLS Full (aws-ses.md §11) |
| El enlace de una prueba no pasa por el dominio de seguimiento | «Email tracking» en «Marketing only»: un envío transaccional sale sin seguimiento | Prueba con una campaña filtrada a una dirección (aws-ses.md §11) |
| Let's Encrypt no emite el certificado | El DNS aún no apunta al servidor, o el proxy interfiere | Comprueba el registro; prueba con nube gris y vuelve a desplegar |
| El panel muestra enlaces a la landing o a las docs de Plunk | Faltan `LANDING_URI`/`WIKI_URI` | Apúntalos al propio panel |
| `AVISO: el parche de arranque no aplica…` en el log | La versión nueva cambió el script de arranque | Funciona, pero arranca todo; revisa operations.md §3 |
| Un cambio de variable no tiene efecto | No está en la sección `environment` del compose, o se reinició en vez de desplegar | Añádela al compose y pulsa Deploy |
| Tras guardar el env por la API, SES deja de funcionar | Se sobrescribieron las claves de AWS con los valores ocultos | La persona vuelve a pegarlas en Dokploy y despliega; no escribas el env por la API después de pegar claves |
| La oficial 0.20.0 o posterior no arranca: `domains differing only in case within one project` | Su migración encontró el mismo dominio dos veces en un proyecto, con distintas mayúsculas | Junta las filas y despliega otra vez (plunk-lite.md §5) |
| Plunk Lite falla al leer los proyectos tras haber pasado a la oficial 0.20.0 o posterior | Esa migración borró `projects.secret` | Sigue en la oficial, o vuelve a la copia de Postgres de antes (plunk-lite.md §5) |
| El MCP de Dokploy no ve el proyecto | La clave de API es de otra organización de Dokploy | Clave creada en la organización correcta y reiniciar el MCP |
| Leer logs con filtro de búsqueda devuelve error 500 | Fallo intermitente del filtro `search` del MCP de Dokploy | Lee sin filtro, o reintenta |

## AWS SES

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| No aparece `AWS SES quota: …` en el log; errores `InvalidClientTokenId` | Claves aún de ejemplo o mal pegadas | La persona revisa `AWS_SES_ACCESS_KEY_ID`/`SECRET` y despliega |
| `AccessDenied` en SES con claves correctas | Cambió la IP pública del servidor, o la región no coincide | Ejecuta `ses_setup` con la IP nueva; misma región en env y AWS |
| Plunk no marca entregas, aperturas ni rebotes | Suscripción SNS sin confirmar o eventos sin configurar | `ses_check`; aws-ses.md §1 "Orden" |
| `[WEBHOOK] SNS message rejected — topic is not in this AWS account` en el log | El topic está en otra cuenta que las claves de SES | Usa claves y topic de la misma cuenta (aws-ses.md §1) |
| SNS recibe 503 `Could not verify SNS topic`; en el log, `[SNS] Could not look up the AWS account` | Plunk no pudo llamar a STS: claves mal pegadas o sin salida a `sts.<región>.amazonaws.com` | Revisa las claves y la salida a internet; SNS reintenta, así que los eventos no se pierden mientras dure su margen |
| En el sandbox no llega el email | El destinatario no está verificado en SES | Envía al simulador o verifica la dirección (aws-ses.md §5) |
| La dirección verificada sigue en `PENDING` | No se pulsó el enlace de AWS, o caducó (24 h) | Mira Spam y Promociones; si caducó, borra la identidad y créala otra vez (aws-ses.md §5) |
| Tras salir del sandbox sigue enviando a 1/s | Plunk lee la cuota solo al arrancar | Reinicia el contenedor `plunk` |
| No se puede cambiar el plan de precios de SES | Hay una petición de producción en revisión | Espera la respuesta de AWS |
| AWS deniega la producción | Falta contexto de cómo se obtienen los contactos, o la web no muestra formulario | Responder en el mismo caso (aws-ses.md §6), sin reenviar la petición |
| DKIM `PENDING` o `FAILED` | Registros DNS mal o en otra zona | `check_dns.sh` y dns.md §4 |
| «Removed here, but not at SES» al quitar una supresión | La política de `plunk-ses` no tiene `ses:DeleteSuppressedDestination` (en el log, `AccessDeniedException`) | Ejecuta `ses_setup` otra vez. No hay que reiniciar. Si SES aún la tiene, el siguiente envío la suprime otra vez: quítala de nuevo |
| «SES did not answer» al quitar una supresión | SES no respondió en 2 s, o las claves de AWS no valen. No se ha quitado de Plunk | Reinténtalo. Si se repite, mira el mensaje en el log (`[SES] Could not remove`) |
| Una persona no recibe nada, aunque está suscrita | Su dirección está en la lista de supresión | Filtra por «Suppressed» en Contactos. Quítala en su ficha solo si te ha pedido volver, sobre todo tras una queja |
| El filtro «Suppressed» da «too many to filter on» | Más de 20.000 suprimidos con contacto en el proyecto | El filtro no se puede usar. Etiquetas, fichas y envíos siguen igual |
| `[WORKFLOW-RECOVERY] Sweeping again after a gap` en el log | Normal 2 o 3 veces tras arrancar: las ejecuciones colgadas no se revisan hasta llevar 10 minutos de barridos seguidos | Nada, salvo que siga pasados unos 15 minutos o reaparezca sin reinicio: entonces mira si Redis o la base de datos se han caído |
| Plunk avisa «AWS dead-letter queue not readable» | La política de `plunk-ses` no tiene el statement `PlunkDLQ`, o la DLQ es de otra región o cuenta | Ejecuta `ses_setup` otra vez (aws-ses.md §2); el aviso se cierra solo con la siguiente lectura correcta |

## Uso

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| 401 en `/v1/send` | Clave pública o equivocada | Usa la `sk_` del proyecto |
| 422 `Request validation failed` | Un campo llega vacío; a menudo la variable de la plataforma tiene otro nombre (`{{asunto}}` en vez de `{{subject}}`) | Lee el detalle de la respuesta y la lista de variables de la plataforma |
| 400 en `/v1/send` | HTML sin escapar dentro del JSON | Que la plataforma escape `{{html}}` |
| Rechazo del remitente | `from` fuera de un dominio verificado | Usa una dirección del dominio de envío |
| 413 en `/v1/send` o en el panel | Petición de más de 10 MB (nginx) o, de más de 2 MB fuera de `/v1/send` | Adjuntos de unos 7 MB como mucho; las imágenes, subidas al editor y no pegadas en base64 |
| 413 `INVALID_REQUEST_BODY` («holds more than 50000 values», «is nested deeper than 64 levels») | El JSON lleva demasiados valores o niveles | Parte la petición en varias |
| 415 `Unsupported charset` | El JSON no va en UTF-8 | Envíalo en UTF-8 |
| 503 «Too many large sends in progress» | Más de 8 envíos grandes (más de 2 MB) a la vez | Reintenta tras el `Retry-After`; repártelos en el tiempo |
| 429 «Too many login attempts» | 10 intentos fallidos con ese email en 15 minutos | Espera 15 minutos; un login correcto pone la cuenta a cero |
| 429 en `/v1/track`, `/v1/send` o contactos | Límite de peticiones por proyecto (`RATE_LIMIT_ENABLED`, activado en la plantilla) | Respeta `Retry-After`. Si una integración propia lo necesita de verdad, sube `RATE_LIMIT_*_PER_SECOND` en el env |
| Emails marcados como abiertos sin abrir | Precarga del píxel por Gmail/Apple/antivirus | using-plunk.md §4 |
| Enlaces de acceso que "ya se usaron" | El seguimiento de clics y los antivirus los abren antes | Tracking en "Marketing only" |
| Altas de eventos o de contactos suscriben a gente sin consentimiento | Imagen oficial, o Plunk Lite anterior a esta corrección: `/v1/track` o `POST /contacts` sin `subscribed`, o un email entrante, suscriben al contacto nuevo | Actualiza a la última Plunk Lite; con la oficial, añade `"subscribed": false` (que también da de baja a quien ya estaba suscrito) |
| Un workflow que arranca con un evento no manda sus emails a contactos nuevos; el email sale como fallido, «Contact is unsubscribed from marketing emails» | En Plunk Lite, `/v1/track` sin `"subscribed": true` crea el contacto sin suscribir, y un email de marketing se salta a quien no está suscrito | Plantillas transaccionales para esos pasos (compras, accesos), o `"subscribed": true` cuando haya consentimiento de boletín |
| 403 «Public keys are switched off» en `/v1/track` | `PLUNK_LITE_PUBLIC_TRACK=off` y la llamada usa la `pk_` | Llámalo desde el servidor con la `sk_`, o vuelve a poner `on` |
| 403 al usar `segments` en `/v1/track` | Los segmentos solo se admiten con la `sk_` (solo da 403 si nombra un segmento: `[""]` pasa) | Llama desde el servidor con la `sk_` |
| 422 `segments.0` «Invalid uuid» con `[""]` | Plunk Lite anterior a sha-aaefd2b | Actualiza la imagen |
| Una bienvenida en `contact.subscribed` no arranca para un contacto nuevo | Plunk Lite anterior a sha-aaefd2b (o la oficial): el evento solo salía al pasar de no suscrito a suscrito | Actualiza la imagen |
| 422 «Some segments cannot take contacts» | Un id de `segments` no existe, es de otro proyecto o es un segmento con filtros | Usa ids de segmentos estáticos del proyecto |
| 400 `Filter "<campo> <operador>" needs …` | El valor no se puede comparar: un rango sobre un dato con algo que no es texto ni número, una ventana de tiempo que no es un número o pasa de 100 años, una fecha de alta que no es una fecha | Corrige el valor. Si ya estaba guardado en un segmento o una campaña, edítalo allí: hasta entonces no se cuenta ni se envía, y una condición de workflow sobre ese segmento falla con aviso |
| Una condición de workflow sobre «Not equals» va por «no» para algunos contactos | No tienen ese dato: «Not equals» y «Does not contain» solo se cumplen con el dato presente | Combínala con «Does not exist» en otra rama, o usa el botón «Include contacts without this field» en los segmentos |
| 400 «Not enough SES quota» al enviar una campaña | No cabe en el 95 % de la cuota de SES de 24 horas, contando lo enviado y lo que les falta a las campañas en curso | Envíala o prográmala cuando haya cuota, o pide más a AWS |
| «Could not read the account's status» en el log | La política de IAM no tiene `ses:GetAccount` | Ejecuta `ses_setup` otra vez (aws-ses.md §1). Mientras tanto, la pausa se deduce solo de los rechazos |
| Aviso «Amazon SES» en el banner y los emails parados | SES dio la cuota diaria por agotada o pausó la cuenta: la cola espera (15 min) o se pausa y prueba cada 30 min | Mira la cuenta en SES (aws-ses.md). El aviso se cierra solo con el primer email que sale |
| Aviso «Temporary bounces» con varios contactos del mismo proveedor | El proveedor puede estar rechazando al remitente, no ser buzones muertos | Mira la reputación (dns.md §9) y quita esas supresiones en la ficha, una a una. Filtra Contactos por Suppressed para verlos todos |
| «Temporary bounces: on hold»: «20 or more temporary-bounce suppressions in 7 days» (en una imagen anterior, «no more are until the count drops») | Freno de unos 20 cortes en 7 días; hasta 200 para los buzones llenos de contactos que no están suscritos ni en pausa y nunca recibieron nada (una imagen anterior, 20 para todos) | Quitar supresiones no lo baja: revisa la causa; los demás siguen sin cortarse hasta que baje la cuenta |
| Clics en las estadísticas que nadie hizo, o un workflow que arranca solo | Antivirus que SES no marca como automáticos | Plunk solo descarta los `Likely`; no hagas depender de un clic algo importante |
| El workflow no se dispara | El nombre del evento no coincide exactamente | Mismo texto, mayúsculas y espacios incluidos |
| `{{orderId}}` sale `[object Object]` en un email de workflow | Imagen anterior a sha-8560953 (o la oficial anterior a la 0.20.0) con un campo `{value, persistent: false}` | Actualiza; mientras tanto, `{{orderId.value}}` |
| `{{orderId.value}}` sale vacío, o una condición sobre `event.orderId.value` deja de cumplirse | Desde sha-8560953, un campo `{value, persistent: false}` se usa como su valor | `{{orderId}}` y `event.orderId` |
| En un email o un Webhook de workflow, `{{email}}` o `{{id}}` no son los del contacto | Imagen anterior a sha-8560953: un evento con `email` o `id` los tapaba | Actualiza. Los del evento están en `{{event.email}}` y `{{event.id}}` |
| 403 con un remitente que lleva mayúsculas en el dominio | Imagen anterior a sha-8560953 | Actualiza, o escribe el dominio en minúsculas |
| `{{código postal}}`, o cualquier campo con espacios y acentos, sale vacío | Imagen anterior a sha-2e62708, o la variable lleva un filtro | Actualiza. Con un filtro, `{{data["código postal"] \| upcase}}` |
| Una condición de workflow «igual a 1000» nunca se cumple y el dato es texto | El valor se guardó como número, con una imagen anterior a sha-2e62708 | Actualiza, abre la condición, vuelve a escribir el valor y guarda: las ya guardadas no se corrigen solas |
| Un email que se abría en Visual se abre ahora en HTML | Desde sha-2e62708, pasa si lleva un estilo que el editor visual borraría | Edítalo en HTML. Pasar a Visual pide confirmación y pierde esos estilos |
| Un segmento con «email igual a» cambia de miembros al actualizar | Desde sha-2e62708, `_` y `%` ya no son comodines ahí | Es lo correcto. Para buscar por una parte de la dirección, «contiene» |
| Una integración deja de reconocer los errores 422 | Desde sha-7e882f6 (zod 4) cambian sus códigos y textos | Mira el estado, no el texto (plunk-lite.md §4) |
| `[TEMPLATE] Left blank the part of a template that failed` en el log | Un dato del contacto o del evento que Liquid no puede escribir (un objeto, `100%` en `url_decode`, un rango enorme): ese email sale con un hueco y los demás, bien | Corrige ese dato, o la plantilla si lo usa de otra forma |
| Entrar con GitHub o Google vuelve al login sin mensaje | El proveedor no da el email por verificado | Verifica el email en GitHub o Google, o entra con contraseña |
| Un paso Webhook falla con `Webhook responded with HTTP 403` | Un WAF o una protección contra bots delante del receptor (Cloudflare, por ejemplo) frena las peticiones del servidor | En el receptor, una excepción para la ruta del webhook. El paso manda `user-agent: node` salvo que ponga el suyo; mejor no filtrar por ese valor |
| Un paso Webhook falla con `Webhook redirected to another origin, not followed: <origen>` | El receptor redirige a otro host, a otro puerto o de `http://` a `https://`, y Plunk Lite no manda las cabeceras ni los datos fuera del origen del paso | Pon en el paso la URL final, la del origen que nombra el error |
| 400 «A webhook URL can only have variables after its host» al guardar un paso Webhook, o el paso falla con `Invalid step configuration: url: …` | La URL lleva una variable en el esquema, el usuario, el host o el puerto | Escribe el host tal cual y pon la variable en la ruta o en la query (`https://app.ejemplo.com/t/{{data.tenant}}`) |
| Un paso Webhook falla con `Webhook URL resolves to a private/internal IP address` | El host apunta (en alguna de sus direcciones) a una IP interna: localhost, la red privada o la del servidor | Usa una URL pública. Plunk Lite bloquea las direcciones internas a propósito, también tras una redirección |
| El pie de avisos de una plantilla con tema sale en inglés | Los contactos no tienen `locale` y el proyecto está en inglés, el idioma por defecto | Cambia el idioma del proyecto en Settings, o escribe el texto en el pie de avisos del inglés (Settings → Brand) |
| Un email de workflow falla con «Contact opted out of this kind of email» | El contacto se dio de baja del tema de esa plantilla | Es lo esperado. Si fue por error, sácalo del segmento del tema |
| 422 `OPT_OUT_SEGMENT_MISSING`, o aviso «Template "…"» | Falta el segmento del tema de la plantilla | Elige otro segmento en la plantilla o quita el tema |
| Una campaña no se envía: «The opt-out segment of this campaign no longer exists» | Falta el segmento del tema de la campaña | Elige otro segmento en «Campaign type» o quita el tema; si está programada, cancélala a borrador antes |
| «Cannot delete segment: it is the opt-out topic of the campaign(s) …» | Lo usa una campaña en borrador, programada, enviándose, o enviada o cancelada sin archivar | Quítalo de los borradores y archiva las enviadas: sus emails enlazan al segmento |
| «Cannot change the opt-out topic of a scheduled campaign» o «Cannot change the type of a scheduled campaign» | En una programada el tema y el tipo forman parte de la audiencia | Cancélala a borrador, cámbialo y vuelve a programarla |
| La espera con fecha no deja guardar el margen (`spread_overlaps_next`) | El margen se mete en la siguiente espera con fecha y haría saltarse emails | Reduce el margen o separa más las dos fechas |
| Gmail aplaza un aviso que sale a miles de contactos a la vez | Muchos emails en el mismo minuto desde un remitente con poco historial | «Spread sends over» en la espera con fecha (plunk-lite.md §2) |
| No aparece el selector "Email tracking" | Falta `SES_CONFIGURATION_SET_NO_TRACKING` | Defínela y despliega |
| "He olvidado mi contraseña" no envía nada | Platform emails desactivados | `PLUNK_API_KEY` + `PLUNK_FROM_ADDRESS` (using-plunk.md §5) |
| Las respuestas a los emails se pierden | `reply` apunta a un dominio sin buzón o sin servidor de correo activo | Usa un buzón real; comprueba su MX |
| `[WEBHOOK] Unknown event type: Send` en el log | El configuration set publica SEND (montado con una versión anterior de esta skill) y Plunk no lo usa | Inofensivo, pero duplica las llamadas al webhook: quita SEND con `sesv2:UpdateConfigurationSetEventDestination` (mismo `SnsDestination`, `Enabled: true`) en los dos sets |

## MCP remoto (claude.ai)

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| "No se pudo registrar con el servicio de inicio de sesión" al conectar | Cloudflare bloquea `/.idp/` y `/.auth/` (regla WAF contra rutas con `/.`) | mcp-remote.md §7 |
| Envío a varios, campaña o activar workflow falla con `-32021` | claude.ai no admite la confirmación de Plunk | mcp-remote.md §5 |
