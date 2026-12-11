# QuedóFirmado — README

> **Nombre provisional:** verificar marca y dominio antes de vender con este nombre en firme.
> **Estado:** v4 voz natural · resumen en pantalla, de validación (concierge/semi-manual). Todavía no cobra dentro de la app y no promete ingresos ni validez legal. La voz (dictado y conversación) necesita el link HTTPS: https://abnieto-coder.github.io/quedofirmado/

## Qué es

**QuedóFirmado** es una herramienta simple para contratistas y técnicos hispanos independientes de 1–4 personas (remodelación, plomería, electricidad, HVAC, pintura, jardinería, instalación) en EE. UU. y LatAm.

El problema que ataca: el técnico pierde dinero cuando el cliente pide cambios verbales que luego no quiere pagar (“eso ya estaba incluido”), cuando cotiza en un idioma que no domina, y cuando al entregar le retrasan el pago alegando detalles. Todo queda perdido entre chats y memoria.

La solución: el técnico dicta o escribe el trabajo **en español** (+ fotos) y genera un **link bilingüe firmable** para que su cliente acepte desde el celular, sin instalar app, en tres momentos:

1. **Alcance/propuesta** antes de empezar (qué incluye, qué no, precio, anticipo, vigencia).
2. **Cambio extra** con precio, aprobado antes de ejecutarlo.
3. **Entrega** con fotos antes/después y firma con el dedo.

No es un CRM, ni agenda, ni facturador, ni pasarela de pagos. Es el **expediente de cobro**: tres aceptaciones chicas que dejan claro lo acordado.

**Precios hipótesis a validar** (no promesa de ingreso): EE. UU. hispano **US$19/mes fundador** o **US$12 por 10 documentos**; México/LatAm **$199 MXN/mes** o **$149 MXN por 10 documentos**. En esta etapa el cobro es manual por PayPal/Payhip y la activación también (ver `kit-validacion.md`, sección 6).

## Cómo abrir y probar `index.html`

Es un solo archivo HTML sin dependencias ni instalación.

**Opción recomendada para la voz — link HTTPS:** abre https://abnieto-coder.github.io/quedofirmado/ en el celular (Chrome/Edge en Android va mejor). El dictado y “Crear hablando” solo funcionan en `https://` (o `localhost`); si abres el archivo local (`file://`) la app te avisa y la voz no arranca, aunque escribir/pegar y la extracción automática sí funcionan.

**Opción A — abrir directo (sin voz):**

1. Entra a esta carpeta: `quedofirmado/`
2. Haz doble clic en `index.html`. Se abre en tu navegador predeterminado.
3. Recorre la demo, crea un documento de prueba y genera su link.

**Opción B — servidor local (recomendada para probar dictado y en el celular):**

1. Abre una terminal en esta carpeta.
2. Ejecuta: `python -m http.server 8000` (en algunos equipos es `python3 -m http.server 8000`).
3. En la computadora abre `http://localhost:8000`.
4. Para probarlo en tu celular conectado a la **misma red Wi-Fi**, abre `http://[IP-de-tu-computadora]:8000` (la IP se ve en la configuración de red de tu equipo).
5. Para detener el servidor: `Ctrl + C` en la terminal.

> Nota: el dictado por voz solo funciona en contextos seguros (`https://` o `localhost`). Con doble clic (`file://`) verás el aviso de archivo local; usa el link HTTPS, el servidor local, o escribe/pega el texto: la extracción automática funciona igual sin dictado. Botón “Probar micrófono” en la pantalla de crear para diagnosticar permiso/navegador.

**Prueba mínima recomendada (5 minutos):** crea una propuesta con datos inventados → genera el link → mándatelo a ti mismo por WhatsApp → ábrelo como cliente → acepta/firma → vuelve y revisa que el expediente muestre el estado actualizado. El checklist completo está en `kit-validacion.md`, sección 9.

## Novedades v4 voz natural · resumen en pantalla

- **Resumen sin robot:** al final de “Crear hablando” suena la intro pregrabada (audio 15), el resumen se muestra en una tarjeta grande en pantalla (tipo, cliente, viñetas, total/anticipo/saldo con moneda clara, qué no incluye, vigencia) y cierra la voz pregrabada (audio 16): “Revísalo en pantalla. ¿Genero el link? Di sí o no.” La voz del navegador solo suena si tocas “Escuchar resumen” (apagado por defecto). Al decir “sí” se cancela toda voz en curso y la confirmación es solo el MP3 natural 17.
- **Moneda en pesos por defecto:** si dices “$9000” sin moneda (el reconocimiento convierte “pesos” a $), queda en **MXN — pesos**, no en dólares. USD solo si dices dólares/USD o lo eliges a mano en el selector (esa elección se respeta; la moneda dicha en la conversación actualiza el campo).
- **WhatsApp inequívoco:** “Enviar por WhatsApp” abre WhatsApp para elegir el contacto con el mensaje y el link ya escritos (el `#d=` viaja codificado); además hay botón “Compartir” y “Copiar link” con confirmación visible. Si editas datos después de generar, el link se invalida hasta regenerarlo, y el documento pasa a “enviado” solo al tocar WhatsApp/Compartir (generar no es enviar).

## Novedades v3 voz natural

- **Voz natural pregrabada:** las preguntas de “Crear hablando” suenan con voz humana pregrabada (carpeta `audio/`, 14 MP3); en v3 el resumen con tus datos usaba la voz del navegador (en v4 es visual, ver arriba). Progreso “Paso X de 8” visible.
- **Viñetas profesionales:** el trabajo dictado corrido, sin comas, se ordena solo en viñetas cortas por acción (campo conceptos, resumen, vista cliente y PDF), sin inventar alcance; original en “ver original”.
- **Flujo corregido:** al decir “sí” en el resumen el link se genera directo, sin pedir nombre otra vez ni reiniciar la conversación; decir “no” permite corregir un solo campo.

## Novedades v2 voz

- **🎙 Crear hablando:** la app pregunta por voz (tipo → cliente → trabajo → monto y moneda → anticipo → qué no incluye → vigencia), escucha la respuesta, muestra la conversación en pantalla y al final lee el resumen y pregunta “¿Genero el link?”. Comandos por voz o botones: **repetir**, **saltar**, **detener**; también se puede responder escribiendo.
- **Extracción automática:** al dictar, escribir o pegar el trabajo se rellenan solos tipo, cliente, negocio, conceptos, monto, anticipo (monto, % o “la mitad”), moneda (MXN, USD, EUR, GTQ, PEN, COP, ARS, CLP), vigencia (“válido por siete días” o fecha), qué no incluye e idioma (“en inglés”). Entiende números en palabras: “ocho mil quinientos pesos”, “cincuenta por ciento”. Indicador “✓ extraído: …” y campos recién llenados resaltados.
- **Anti-pisar:** si editas un campo a mano, la extracción automática no lo sobrescribe; el botón “Extraer del texto” sí actualiza todo.
- **Diagnóstico:** aviso si abres el archivo local, errores de micrófono traducidos con qué hacer, y botón “Probar micrófono”.
- **Limpieza de muletillas (v2 voz+):** el dictado se limpia como en Gboard —fuera “eh”, “mmm”, “este…”, “o sea”, “¿no?”, repeticiones y falsos arranques, con capitalización y puntuación— sin tocar significado (“este baño”, “pues sí”, “no incluye” quedan); toggle “Limpiar muletillas al dictar” activado por defecto y enlace “ver original” con la transcripción cruda.

## Flujo en 5 pasos

1. **Captura:** el técnico toca “Crear hablando” y responde por voz, o dicta/escribe de corrido en español qué se hará, precio, anticipo, vigencia y qué **no** incluye. Los campos se extraen solos. Puede agregar fotos.
2. **Borrador editable:** revisa el texto estructurado en pantalla y corrige lo que haga falta. Nada se envía sin su OK.
3. **Link del cliente:** genera el link bilingüe (inglés para clientes en EE. UU., español en LatAm) y lo comparte desde su propio WhatsApp.
4. **Aceptación/firma:** el cliente abre el link en su celular, lee el resumen con monto y exclusiones, y toca “Acepto” (firma con el dedo en la entrega). Sin cuenta y sin instalar app.
5. **Expediente:** el trabajo queda registrado con su estado (propuesto → aceptado → cambio aprobado → entregado) para consultarlo cuando haya una duda o un cobro pendiente.

## Publicado en GitHub Pages

> Publicado en https://abnieto-coder.github.io/quedofirmado/ (repo público `ABNieto-coder/quedofirmado`, solo `index.html` + `README.md` + `audio/`; **nunca** prospectos ni kit interno). Para actualizar: reemplaza esos archivos en el repo y espera a que Pages redespliegue; verifica siempre la versión publicada, no solo tu archivo local.


## Limitaciones honestas

- **Link sin fotos pesadas:** el link lleva el texto del documento; las fotos grandes/pesadas no viajan bien dentro de un link. En la etapa concierge las fotos se comparten aparte (por ejemplo, en el mismo chat de WhatsApp) y el link respalda alcance, precio y aceptación.
- **Firma/aceptación local, sin backend:** no hay servidor ni base de datos central. Los datos y estados se guardan localmente en el navegador/dispositivo donde se usa la v1; si se borra el almacenamiento del navegador o se cambia de equipo, ese historial puede perderse. Tampoco hay sincronización entre dispositivos ni respaldo automático.
- **Sin cuentas ni pagos integrados:** no hay registro de usuarios, contraseñas, suscripciones automáticas ni cobro dentro de la app. El pago (PayPal/Payhip) y la activación son manuales, y el control de documentos usados se lleva en la tabla de seguimiento.
- **La voz depende del navegador y de HTTPS:** dictado y reconocimiento usan la Web Speech API del navegador (las preguntas suenan desde MP3 pregrabados y el resumen es visual); puede no estar disponible o fallar según navegador (Safari/iOS es limitado), permiso de micrófono, red y si la página corre en `https://`/`localhost` (en `file://` no funciona). La app lo diagnostica en pantalla y siempre queda la alternativa de escribir, pegar o dictar con el micrófono del teclado. La extracción automática es por reglas en español: frases raras pueden requerir corrección a mano (por eso todo es editable y nada se envía sin tu OK).
- **No es asesoría legal:** QuedóFirmado deja evidencia ordenada de lo acordado (alcance, precio, cambios, entrega), pero no reemplaza un contrato formal ni garantiza que la aceptación/firma sea exigible en un juicio; eso depende de la jurisdicción y del caso. Para trabajos grandes o riesgosos, corresponde consultar a un abogado local. Tampoco emite facturación fiscal (CFDI/IRS).
- **Marca por verificar:** “QuedóFirmado” es un nombre provisional. Antes de invertir en logo, dominio o publicidad hay que verificar disponibilidad de marca y dominio en los mercados donde se venda.
- **Sin garantías de resultado:** la herramienta ordena el acuerdo; no garantiza que el cliente acepte, pague a tiempo ni que el técnico consiga más trabajo.

## Estructura de archivos

```text
quedofirmado/
├── index.html          # App v4 en un solo archivo (crear hablando, extracción automática, demo, link, aceptación/firma, expediente local)
├── audio/              # 17 MP3 pregrabados (preguntas, resumen intro/cierre, link listo)
├── README.md           # Este archivo: qué es, cómo probarlo, publicación y limitaciones
├── kit-validacion.md   # Kit de ventas/validación 72 h: mensajes, guion, objeciones, cobro manual, métricas
├── prospectos.md       # Lista de prospectos para la validación (material de trabajo interno)
└── prospectos.csv      # La misma lista en formato tabla para hoja de cálculo
```

> Los archivos de prospectos son internos: no se publican ni se comparten con terceros.

## Siguientes pasos (ordenados)

1. **Probar contigo mismo** el flujo completo con el checklist de `kit-validacion.md` (sección 9) y corregir solo lo que bloquee entender/crear/aceptar.
2. **Validar 72 horas:** contactar 15 prospectos (10 EE. UU. hispano + 5 locales/LatAm), ofrecer 1 documento gratis con trabajo real entregado en <2 h, y registrar todo en la tabla de seguimiento.
3. **Aplicar el criterio sin autoengaño:** éxito = ≥4 pruebas con trabajo real y ≥3 anticipos pagados; muerte = <2 pruebas reales o nadie paga. Si muere, pivotar (runner-up: Cobro Sin Pena) sin seguir construyendo.
4. **Cobrar y activar manualmente** a los primeros pagados (PayPal/Payhip ya existentes, sin crear cuentas/productos a la carrera) y llevar el control de documentos/mes en la tabla.
5. **Mantener GitHub Pages** actualizado solo con `index.html` + `README.md` + `audio/`, sin subir datos de prospectos/clientes.
6. **Verificar marca y dominio** antes de gastar en identidad o publicidad.
7. **Automatizar solo lo que los pagados pidan:** si a 30 días hay 10 pagados sin ads y ≥50 % genera su segundo documento, priorizar backend mínimo (cuentas, respaldo del expediente, fotos en el link) sobre funciones nuevas. Si no, entrevistar a los que no repitieron antes de construir más.

## Nota de integración (QA + Gemini, 2026-12-11)

- Pruebas automatizadas v4: **294 PASS, 0 FAIL** (harness y salida en `hidden_files/quedofirmado/` del goal). Método: JS real extraído de `index.html`, `node --check` y DOM simulado en Node con SR/TTS/Audio/share falsos (incluye moneda MXN/USD, resumen sin TTS automático, WhatsApp codificado, href obsoleto y estado enviado); **no** hay navegador headless en la VM, así que falta la pasada en celular real (dictado, firma con dedo, apertura de WhatsApp) antes de mostrarlo a prospectos.
- Limitación extra v1: la interfaz de la vista cliente es bilingüe ES/EN, pero el **texto libre** (conceptos, notas, exclusiones) se muestra tal como lo escribió el contratista; no se traduce solo. Para cliente en inglés, escribir conceptos en inglés o pedir a Milo que los traduzca en modo concierge.
- Copy: evitar prometer “instantáneo/IA en segundos”, “contrato legal blindado” o similar. Decir: registro de aceptación / acuerdo de alcance / constancia de entrega, procesamiento en minutos (revisión Gemini, guardada en hidden_files).
