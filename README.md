# ECOE-IA · Apps del profesorado y del alumnado (v1.1)

Facultad de Medicina de Albacete (UCLM). Dos apps web, publicadas con GitHub Pages:

- **App del profesorado** (`docs/profesor/`): genera casos ECOE con el *Prompt maestro de generación v3.1*, permite validarlos, publica prácticas con códigos de acceso y **lee las conversaciones del alumnado**.
- **App del alumnado** (`docs/alumno/`): práctica de anamnesis con un paciente simulado, **por escrito o hablando** (voz en tiempo real), con órdenes «exploro…», «solicito…», «fin» y comentarios orientativos al final.

La IA puede ser **OpenAI** o **Gemini (Google)**. El profesorado elige cuál al generar cada caso y al publicar cada práctica. Las claves **no están en las páginas**: las guarda un servidor pequeño (`worker/`, Cloudflare Workers con base de datos D1), que también guarda los casos y las conversaciones y aplica los límites de uso.

```
Navegador (GitHub Pages) ──► Servidor del proyecto (Cloudflare Worker + D1) ──► OpenAI  o  Gemini
                                claves, casos, contadores y conversaciones
```

## Novedades de la v1.1
- **Conversaciones para el profesorado.** Pestaña «4. Conversaciones del alumnado»: lista, lectura, descarga en .txt, exportación a CSV y borrado. Se guarda la transcripción (escrita y hablada), **no el audio**. Es anónima: código de acceso y, si el alumno quiere, un nombre. **Se borra sola a los 90 días** (`DIAS_CONSERVACION`). Se activa o desactiva en cada práctica; el alumnado ve el aviso antes de empezar.
- **Elegir entre OpenAI y Gemini.** Para la generación de casos y para cada práctica (modo escrito, hablado y retroalimentación). Para comparar las dos con el mismo caso, publíquelo dos veces, una con cada IA.
- **Voz con Gemini Live.** El servidor crea un permiso temporal de un solo uso con la configuración bloqueada (modelo, voz e instrucciones del paciente); el navegador no recibe el guion.
- **Base de datos D1** en lugar de KV. El plan gratuito de KV solo admite 1.000 escrituras al día, insuficiente para una clase; D1 admite 100.000.

## Qué hace falta

| Cuenta | Para qué | Coste |
|---|---|---|
| OpenAI Platform (la de la Facultad) | IA, opción 1 | Según uso, con tope estricto |
| Gemini API con facturación (Google AI Studio) | IA, opción 2 | Según uso, con tope mensual |
| Cloudflare (gratuita) | Servidor y base de datos | Gratis hasta 100.000 peticiones y 100.000 escrituras al día |
| GitHub | Publicar las páginas | Gratis si el repositorio es público; si es privado, GitHub Pages necesita un plan de pago o GitHub Education |

Basta con **una** de las dos IA. Si solo configura una clave, solo aparece esa opción.

## Puesta en marcha (una sola vez, ~40 minutos)

### 1a. OpenAI: proyecto con tope de gasto
1. En platform.openai.com, crea un **proyecto nuevo** solo para estas apps (p. ej. «ECOE-practica»), separado del de la tesis.
2. En *Project settings → Limits*, fija un **presupuesto mensual con límite estricto**. Al alcanzarlo, la API deja de responder hasta el mes siguiente. Añade una alerta (p. ej. al 50 %).
3. Crea una **clave de API del proyecto** y guárdala para el paso 2.
4. Comprueba que la cesión de datos para entrenamiento está desactivada (*Data controls*).

### 1b. Gemini: proyecto con tope de gasto
1. En aistudio.google.com, crea un proyecto (p. ej. «ECOE-practica») y **activa la facturación** (nivel de pago). En el nivel gratuito Google puede usar los datos para mejorar sus productos: no lo uses con alumnos.
2. En *Spend* (aistudio.google.com/spend), fija un **Monthly spend cap**. Ojo: Google lo aplica con unos 10 minutos de retraso, así que no es un corte instantáneo.
3. Crea una **clave de API** de ese proyecto y guárdala para el paso 2.
4. La suscripción personal de Gemini (Google AI Pro) **no sirve** para esto: la API se factura aparte.
5. Protección de datos: el DPA firmado con OpenAI no cubre a Google. Revisa los términos de la API de Gemini o usa Google Cloud (Vertex AI) con región UE si se quiere un contrato de tratamiento de datos institucional.

### 2. Cloudflare: el servidor
```bash
cd worker
npm install
npx wrangler login
npx wrangler d1 create ecoe-ia                # copia el database_id en wrangler.toml
npx wrangler secret put OPENAI_API_KEY        # la clave del paso 1a (si usa OpenAI)
npx wrangler secret put GEMINI_API_KEY        # la clave del paso 1b (si usa Gemini)
npx wrangler secret put CLAVE_PROFESORADO     # contraseña común del profesorado
npx wrangler secret put FIRMA_TOKENS          # un texto aleatorio largo
npx wrangler deploy                           # devuelve https://ecoe-ia.<tu-subdominio>.workers.dev
```
Las tablas se crean solas la primera vez. Antes de desplegar, revisa en `wrangler.toml`:
- `ORIGENES`: la dirección de GitHub Pages (p. ej. `https://usuario.github.io`).
- `DIAS_CONSERVACION`: días que se guardan las conversaciones (90).
- Modelos y voces permitidos de cada IA (`MODELOS_TEXTO`, `MODELOS_VOZ`, `VOCES` para OpenAI; `MODELOS_TEXTO_GEMINI`, `MODELOS_VOZ_GEMINI`, `VOCES_GEMINI` para Gemini). **El primero de cada lista es el predeterminado.** Comprueba los nombres exactos antes de desplegar: cambian a menudo.
- Topes diarios globales: `MAX_SESIONES_VOZ_DIA_TOTAL`, `MAX_TURNOS_TEXTO_DIA_TOTAL`, `MAX_GENERACIONES_DIA`.
- `OPENAI_BASE`: déjalo así salvo que OpenAI habilite la residencia de datos en la UE a la cuenta (`https://eu.api.openai.com/v1`).

**Si ya tenías desplegada la v1**: crea la base D1 como arriba y vuelve a desplegar. Las prácticas publicadas con la v1 (guardadas en KV) no se migran: vuelve a publicarlas. Después puedes borrar el KV con `npx wrangler kv namespace delete`.

### 3. GitHub Pages: las páginas
1. Edita `docs/config.js` y pon la dirección del servidor del paso 2.
2. En el repositorio: *Settings → Pages → Deploy from a branch → main → /docs*.
3. Las apps quedan en `https://usuario.github.io/<repositorio>/profesor/` y `.../alumno/`.

## Uso
1. **Profesorado**: entra con la contraseña, rellena el formulario, pulsa *Montar prompt*, elige la IA y el modelo y pulsa *Generar con la API* (adjuntando los PDF). Revisa el caso (pestaña 2). En la pestaña 3, pégalo y publica la práctica: IA, modos, modelos, voz, minutos por conversación, límites por código, número de códigos y si se guardan las conversaciones.
2. **Alumnado**: abre la app, escribe su código, lee el aviso, escribe su nombre si quiere y elige *Hablar* o *Escribir*.
3. **Revisar**: pestaña 4 de la app del profesorado. Filtra por práctica, abre cada conversación o exporta todas a CSV (se abre en Excel).

## Control del gasto (tres capas)
1. **Tope del proveedor**: límite estricto del proyecto de OpenAI y/o *Monthly spend cap* del proyecto de Gemini.
2. **Topes del servidor**: conversaciones habladas y mensajes por código y día; topes diarios globales; duración máxima de cada conversación hablada (en Gemini, el permiso temporal caduca a la vez).
3. **Lista de modelos permitidos** en `wrangler.toml`.

Estimación orientativa por práctica hablada de 10 minutos (confirmar con un piloto): 0,3-1 $ con `gpt-realtime-2.1-mini`; unas 3-4 veces menos con Gemini Live. El modo escrito es mucho más barato con cualquiera de las dos.

## Límites conocidos
- **Modo escrito** (las dos IA) y **voz con Gemini**: el guion del paciente se queda en el servidor.
- **Voz con OpenAI**: la Realtime API envía al navegador la configuración de la sesión; un alumno con conocimientos técnicos podría leer el guion. Es una práctica formativa: no uses casos de examen.
- Las transcripciones de voz son las que genera cada IA: pueden tener errores.
- La conversación se guarda tras cada respuesta del paciente y al terminar; si el alumno cierra la página de golpe, se intenta guardar al salir.
- La voz con Gemini usa la API de permisos temporales, que Google marca como experimental (v1alpha). Si cambia, habrá que adaptar `vozGemini` en el servidor y en la app del alumnado.
- Solo se ha probado con simuladores de OpenAI y de Gemini. **Antes de usarlo con alumnos, haz una prueba real con cada IA.**

## Protección de datos
Uso docente, fuera de la tesis ECOE-IA. Lo que escribe el alumno y su voz se envían a la IA elegida (OpenAI con la cuenta de la Facultad y DPA firmado; Gemini según los términos de su API de pago). Las transcripciones guardadas son anónimas por diseño (código y nombre opcional), están en Cloudflare D1 y se borran solas a los 90 días. La app avisa al alumnado antes de empezar y le pide no decir datos personales. Si algún día se quiere investigar con estas prácticas, haría falta una solicitud al CEIS.
