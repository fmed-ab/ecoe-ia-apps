# ECOE-IA · Documentación técnica

Para quien instala o mantiene las apps. La guía de uso está en [README.md](README.md).

---

## 1. Cómo funciona

```
Navegador (GitHub Pages) ──► Servidor del proyecto (Cloudflare Worker + base de datos D1) ──► OpenAI  o  Gemini
   páginas sin claves           claves, casos, límites de uso y conversaciones
```

- Las **páginas** (carpeta `docs/`) las publica GitHub Pages. No contienen ninguna clave.
- El **servidor** (carpeta `worker/`) guarda las claves de la IA, los casos, los contadores de uso y las conversaciones, y aplica los límites. Es el único que habla con OpenAI o Gemini.
- El guion del paciente se queda en el servidor. En el modo escrito y en la voz con Gemini no llega nunca al navegador del alumno. En la voz con OpenAI sí viaja al navegador (ver «Límites»).

### Qué hace cada IA en la aplicación

| Tarea | Qué se envía a la IA | Quién la inicia |
|---|---|---|
| Generar un caso | El prompt maestro v3.1 con los parámetros y los PDF de fuentes | Profesorado |
| Paciente simulado (escrito) | El guion del caso y el historial de la entrevista | Alumnado |
| Paciente simulado (hablado) | El audio del alumno, en tiempo real | Alumnado |
| Comentarios orientativos | La transcripción y la lista de anamnesis del caso | Alumnado, al terminar |

### Topes del servidor

Además del tope de gasto de cada proveedor y de los límites de cada práctica, hay topes diarios para todos: `MAX_SESIONES_VOZ_DIA_TOTAL` = 300, `MAX_TURNOS_TEXTO_DIA_TOTAL` = 6000 y `MAX_GENERACIONES_DIA` = 60.

---

## 2. Instalación (solo la primera vez)

Ya está hecha para la Facultad. Estos son los pasos para repetirla.

### 2.1 Cuentas necesarias

| Cuenta | Para qué | Coste |
|---|---|---|
| OpenAI Platform | IA, opción 1 | Según uso, con tope |
| Gemini API con facturación (Google AI Studio) | IA, opción 2 | Según uso, con tope |
| Cloudflare | Servidor y base de datos | Gratis hasta 100.000 peticiones y 100.000 escrituras al día |
| GitHub | Publicar las páginas | Gratis con repositorio público |

Basta con **una** de las dos IA: si solo hay una clave configurada, solo aparece esa opción.

### 2.2 Claves de la IA
- **OpenAI:** en platform.openai.com crea un **proyecto nuevo** solo para estas apps, fija en *Limits* un presupuesto con **límite estricto**, crea una clave en *API keys* y comprueba que la cesión de datos para entrenamiento está desactivada.
- **Gemini:** en aistudio.google.com crea un proyecto y **activa la facturación** (en el nivel gratuito Google puede usar los datos). Fija un *Monthly spend cap* y crea la clave.

### 2.3 Servidor en Cloudflare
Hace falta **Node.js** (versión LTS) instalado. En una terminal, dentro de la carpeta `worker`:

```bash
npm install
npx wrangler login
npx wrangler d1 create ecoe-ia                # copia el database_id en wrangler.toml
npx wrangler secret put OPENAI_API_KEY        # si usa OpenAI
npx wrangler secret put GEMINI_API_KEY        # si usa Gemini
npx wrangler secret put CLAVE_PROFESORADO     # contraseña común del profesorado
npx wrangler secret put FIRMA_TOKENS          # un texto aleatorio largo
npx wrangler deploy
```

Las tablas de la base de datos se crean solas. **No cambies** `binding = "DB"` en `wrangler.toml`.

### 2.4 Páginas en GitHub Pages
1. En `docs/config.js`, pon la dirección del servidor (`window.ECOE_API`).
2. En el repositorio: *Settings → Pages → Deploy from a branch → `main` y carpeta `/docs` → Save*.
3. En `worker/wrangler.toml`, `ORIGENES` debe contener la dirección de GitHub Pages (`https://fmed-ab.github.io`).

### 2.5 Comprobar que funciona
Abre `https://ecoe-ia.fmed-ecoe-ia.workers.dev/api/estado`. Debe salir `{"ok":true,"version":"1-3","proveedores":["openai"]}` (o también `"gemini"`). Si `proveedores` sale vacío, falta la clave de la IA.

---

## 3. Mantenimiento

| Quiero… | Cómo |
|---|---|
| **Cambiar una clave o contraseña** | En la carpeta `worker`: `npx wrangler secret put NOMBRE` y pega el nuevo valor. Se aplica al momento |
| **Añadir Gemini más tarde** | `npx wrangler secret put GEMINI_API_KEY` |
| **Cambiar los modelos permitidos** | Edita `MODELOS_TEXTO`, `MODELOS_VOZ`, `VOCES` (OpenAI) o sus versiones `_GEMINI` en `wrangler.toml` y ejecuta `npx wrangler deploy`. El primero de cada lista es el predeterminado. Comprueba los nombres exactos en la documentación del proveedor |
| **Cambiar la conservación de conversaciones** | `DIAS_CONSERVACION` en `wrangler.toml` y `npx wrangler deploy` |
| **Cambiar los topes diarios** | Las variables `MAX_…` en `wrangler.toml` y `npx wrangler deploy` |
| **Actualizar las páginas** | Sube los archivos nuevos al repositorio. GitHub Pages los publica solo en uno o dos minutos |
| **Ver el uso y los errores** | Panel de Cloudflare → *Workers & Pages → ecoe-ia*, o la tabla de uso de la pestaña 3 |

Si cambias una variable en el panel de Cloudflare, cámbiala también en `wrangler.toml`: el siguiente `npx wrangler deploy` usa los valores del archivo.

Las variables de `wrangler.toml` no son secretas. Las claves **nunca** se escriben en archivos del repositorio: se guardan con `wrangler secret put`.

---

## 4. Límites conocidos

- **Voz con OpenAI:** la Realtime API envía al navegador la configuración de la sesión. Un alumno con conocimientos técnicos podría leer el guion del caso. Es una práctica formativa: no uses casos de examen.
- Las transcripciones de voz las genera la IA y pueden tener errores.
- La conversación se guarda tras cada respuesta del paciente y al terminar. Si el alumno cierra la página de golpe, se intenta guardar al salir.
- La voz con Gemini usa la API de permisos temporales, que Google marca como experimental. Si cambia, habrá que adaptar la función `vozGemini` del servidor y la app del alumnado.
- Los nombres de los modelos cambian a menudo; revísalos antes de cada curso.
- Las pruebas automáticas usan una IA simulada. **Antes de usar un modelo o una voz nuevos con alumnado, haz una conversación real.**
- Se retiran: la API de voz por turnos de OpenAI (6 de enero de 2027) y los modelos de transcripción `whisper-1` y `gpt-4o-*-transcribe` (26 de febrero de 2027). La app ya usa `gpt-transcribe`.

---

## 5. Estructura del repositorio

```
ecoe-ia-apps/
├─ README.md                 Guía de uso
├─ CAMBIOS.md                Historial de versiones
├─ TECNICO.md                Este documento
├─ docs/                      Páginas (GitHub Pages)
│  ├─ index.html              Página de inicio
│  ├─ config.js               Dirección del servidor
│  ├─ profesor/index.html     App del profesorado
│  └─ alumno/index.html       App del alumnado
└─ worker/                    Servidor (Cloudflare)
   ├─ src/index.js            Código del servidor
   ├─ wrangler.toml           Configuración (sin secretos)
   └─ package.json
```

### Rutas del servidor

| Ruta | Quién | Para qué |
|---|---|---|
| `GET /api/estado` | Pública | Comprueba el servidor y qué IA hay |
| `POST /api/prof/entrar` | Profesorado | Entrar con la contraseña |
| `POST /api/prof/generar` | Profesorado | Generar un caso con la IA |
| `GET/POST /api/prof/practicas` | Profesorado | Listar y publicar prácticas |
| `DELETE /api/prof/practicas/{id}` | Profesorado | Borrar una práctica y sus conversaciones |
| `GET /api/prof/practicas/{id}` | Profesorado | Datos de una práctica para volver a publicarla |
| `GET/POST /api/prof/casos` | Profesorado | Listar casos o guardar uno |
| `GET/POST/DELETE /api/prof/casos/{id}` | Profesorado | Abrir, corregir o borrar un caso |
| `GET /api/prof/conversaciones` | Profesorado | Listar conversaciones (y `?completo=1` para el CSV) |
| `GET/DELETE /api/prof/conversaciones/{id}` | Profesorado | Ver o borrar una conversación |
| `GET /api/prof/uso` | Profesorado | Uso de los últimos 7 días |
| `POST /api/alumno/entrar` | Alumnado | Validar el código y recibir la situación |
| `POST /api/alumno/turno` | Alumnado | Un mensaje del modo escrito |
| `POST /api/alumno/voz` | Alumnado | Abrir una conversación hablada |
| `POST /api/alumno/retro` | Alumnado | Comentarios orientativos |
| `POST /api/alumno/guardar` | Alumnado | Guardar la transcripción |

Una tarea programada de Cloudflare se ejecuta cada día a las 03:00 (UTC) y borra las conversaciones caducadas.
