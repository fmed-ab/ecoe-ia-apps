# ECOE-IA v1-3

Apps del profesorado y del alumnado · Facultad de Medicina de Albacete (UCLM)

Este repositorio contiene dos aplicaciones web para preparar y practicar estaciones ECOE de anamnesis con un **paciente simulado por IA**, que responde por escrito o **hablando**:

- **App del profesorado:** genera casos clínicos con la IA, los valida, los publica con códigos de acceso y permite leer las conversaciones del alumnado.
- **App del alumnado:** el estudiante entra con un código y practica la entrevista con el paciente simulado, escribiendo o hablando.

La IA puede ser **OpenAI** o **Gemini (Google)**, a elección del profesorado en cada caso y en cada práctica.

| | Dirección |
|---|---|
| App del profesorado | https://fmed-ab.github.io/ecoe-ia-apps/profesor/ |
| App del alumnado | https://fmed-ab.github.io/ecoe-ia-apps/alumno/ |
| Servidor (Cloudflare) | https://ecoe-ia.fmed-ecoe-ia.workers.dev |
| Código | https://github.com/fmed-ab/ecoe-ia-apps |

> **Es una herramienta docente de práctica formativa, no de evaluación.** No cuenta para la nota ni forma parte del estudio de la tesis ECOE-IA. No uses en ella casos de la ECOE oficial.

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

---

## 2. Guía del profesorado

### 2.1 Entrar
Abre la app del profesorado y escribe la **contraseña común del profesorado**. La sesión dura 12 horas.

### 2.2 Pestaña 1 · Generar caso
1. Rellena los **parámetros obligatorios**: código del caso, especialidad, bloque temático, asignatura, curso, tema o motivo de consulta, diagnóstico objetivo, dificultad, contexto asistencial, duración, perfil y antecedentes del paciente, objetivos docentes, modalidad, número de ítems de anamnesis, autor y fecha, y las guías que debe citar. Los opcionales (peso de los bloques, factores psicosociales) mejoran el resultado.
2. En **«Fuentes y ejemplos»**, carga los PDF, cada uno en su apartado: **capítulo del tratado** usado en clase (solo el capítulo, no el libro entero), **apuntes de clase**, **caso antiguo** (la IA copia su estructura, no su contenido) y, si quieres, **guías o protocolos**. En total, **mínimo 2, óptimo de 3 a 5 y máximo 10**, hasta 20 MB. Puedes añadirlos de uno en uno o varios a la vez, y quitarlos. Los nombres se escriben solos. Si recargas la página, hay que volver a cargar los archivos.
3. Pulsa **Montar prompt**. Se construye el prompt maestro v3.1 con tus parámetros.
4. En la tarjeta **«Generar el caso con la IA»**, elige la **IA** (OpenAI o Gemini) y el **modelo**.
   Marca la **búsqueda web** si quieres que el modelo consulte internet.
5. Pulsa **Generar con la API**. Tarda varios minutos. El caso aparece en un cuadro editable.
6. Opciones del resultado: **Copiar caso**, **Descargar .md** o **Llevar a «Práctica del alumnado»**.

Límite: 60 generaciones al día entre todo el profesorado (`MAX_GENERACIONES_DIA`).

### 2.3 Pestaña 2 · Validar caso
**La validación humana es obligatoria.** Una IA puede cometer errores clínicos. Revisa el caso con la lista de comprobación de esta pestaña y con el apartado «Errores frecuentes a vigilar» antes de publicarlo. El caso consta de las secciones A a K; las que usa la app son:

| Sección | Contenido | Uso en la app |
|---|---|---|
| A | Situación que se le presenta al alumno | Se muestra al alumno al entrar |
| E | Guion del paciente | Instrucciones del paciente simulado |
| F | Exploración física | Se muestra solo cuando el alumno escribe «exploro …» |
| G | Pruebas complementarias | Se muestra solo cuando el alumno escribe «solicito …» |
| H | Lista de anamnesis y planillas | Base de los comentarios orientativos |

El resto de secciones (B, C, D, I, J, K) son material del profesorado y **no se envían a la app del alumnado**.

### 2.4 Pestaña 3 · Práctica del alumnado
1. **Paso 1:** pega el caso validado (o llévalo desde la pestaña 1). La app debe encontrar al menos la sección E.
2. **Paso 2:** indica el título y el curso de la práctica y si el alumno recibe comentarios orientativos (la planilla H.1). Hay también opciones de la ficha imprimible para el alumno, que es una función aparte de la app.
3. **Paso 4 · Publicar:** configura la práctica.

| Opción | Qué hace |
|---|---|
| IA de la práctica | OpenAI o Gemini, para el modo escrito, el hablado y los comentarios |
| Modos permitidos | Escrito, hablado, o ambos |
| Modelo de texto | Para el modo escrito y los comentarios |
| Modelo de voz | Para el modo hablado |
| Sexo, edad y voz del paciente | Se leen del caso; compruébalos. Solo se ofrecen voces del sexo indicado. Son voces de adulto: no hay voces infantiles |
| Minutos máximos por conversación hablada | De 3 a 30 (12 por defecto) |
| Conversaciones habladas por código y día | De 1 a 20 (3 por defecto) |
| Mensajes escritos por código y día | De 10 a 400 (80 por defecto) |
| Número de códigos | 1 = un código común para el grupo. Más de 1 = códigos individuales anónimos, cada uno con sus propios límites |
| Caduca en (días) | La práctica deja de funcionar al caducar |
| Guardar las transcripciones | Si está marcado, el profesorado podrá leer las conversaciones (ver 2.5) |

Al publicar, la app muestra los **códigos** y la dirección de la app del alumnado. **Reparte esos códigos al alumnado.** Para comparar OpenAI y Gemini con el mismo caso, publícalo dos veces, una con cada IA.

Debajo hay la lista de **prácticas publicadas** (con IA, modelos, número de conversaciones guardadas, caducidad y códigos), un botón para **volver a publicarlas** (carga el caso y las opciones; se crea otra práctica con códigos nuevos), otro para **borrarlas** y una tabla con el **uso de los últimos 7 días**. Borrar una práctica desactiva sus códigos y borra sus conversaciones.

### 2.5 Pestaña 4 · Conversaciones del alumnado
- Muestra las transcripciones de las prácticas que tienen activado el guardado: fecha, práctica, código, nombre (si el alumno lo escribió), modo, IA y número de intervenciones.
- **Ver** abre la conversación con la hora de cada intervención y los comentarios orientativos que recibió el alumno.
- Puedes **descargarla en .txt**, **exportar todas a CSV** (se abre en Excel; filtra por práctica con el selector) o **borrarla**.
- Son **anónimas**: se identifican por el código de acceso y, si el alumno quiso, un nombre. **No se guarda el audio.**
- Se **borran solas a los 90 días** de empezar la entrevista (`DIAS_CONSERVACION`).

### 2.6 Pestaña 5 · Casos generados
- Cada caso que genera la IA **se guarda solo** en el servidor. Lo ve todo el que tenga la contraseña del profesorado.
- **Abrir** permite corregirlo, descargarlo, copiarlo o llevarlo a la pestaña 3. **Añadir un caso propio** sirve para guardar uno que ya tenías.
- No caducan: se quedan hasta que alguien los borre. Borrar un caso no afecta a las prácticas ya publicadas con él.

---

## 3. Guía del alumnado

1. Abre la app del alumnado y escribe el **código** que te ha dado el profesor.
2. Lee el aviso de privacidad y marca la casilla.
3. Lee la **situación** del caso. Si quieres, escribe tu nombre (es opcional) para que tu profesor sepa que la entrevista es tuya.
4. Elige **Hablar** o **Escribir**:
   - **Hablar:** pulsa «Empezar a hablar», permite el uso del micrófono cuando lo pida el navegador y saluda al paciente. Si tarda, puedes **cancelar**; la app deja de intentarlo sola a los 45 segundos sin permiso o a los 25 sin conexión. Puedes interrumpirle, silenciar el micrófono o terminar. También puedes escribir durante la llamada. Hay un reloj con el tiempo máximo.
   - **Escribir:** escribe tus preguntas y pulsa Enviar.
5. Órdenes especiales, hablando o escribiendo:

| Orden | Qué pasa |
|---|---|
| «**exploro** el abdomen» | El paciente sale del papel y da los hallazgos de esa zona |
| «**solicito** un electro» | Da el resultado de esa prueba, sin interpretarlo |
| «**fin**» | El paciente se despide y termina la entrevista |

6. Al terminar, **«Terminar y pedir comentarios»** (si el profesor lo activó) da una retroalimentación orientativa: qué ítems de la anamnesis cubriste (con la cita literal de tu pregunta) y cuáles faltaron, la comunicación y algunos consejos. Solo cuentan tus preguntas, no lo que el paciente contó por su cuenta. **No es una nota.**
7. **«Descargar la entrevista»** guarda la transcripción en un archivo de texto.

Consejos: usa un ordenador con **Chrome, Edge o Firefox** actualizados y permite el micrófono. Habla en un sitio tranquilo y con auriculares para evitar el eco.

---

## 4. Control del gasto

Hay tres capas de protección. La primera es la única que corta el gasto real; las otras limitan el uso.

1. **Tope del proveedor**
   - **OpenAI:** *Project settings → Limits*, con un presupuesto mensual y la opción de **límite estricto**. Al alcanzarlo, la API deja de responder.
   - **Gemini:** *Monthly spend cap* del proyecto, en aistudio.google.com/spend. Google lo aplica con unos 10 minutos de retraso, así que no es un corte instantáneo.
2. **Topes del servidor:** conversaciones habladas y mensajes por código y día, topes diarios globales (`MAX_SESIONES_VOZ_DIA_TOTAL` = 300, `MAX_TURNOS_TEXTO_DIA_TOTAL` = 6000, `MAX_GENERACIONES_DIA` = 60) y duración máxima de cada conversación hablada.
3. **Lista de modelos permitidos** en `worker/wrangler.toml`: el profesorado solo puede elegir esos.

**Coste orientativo** (por confirmar con un piloto): una práctica hablada de 10 minutos cuesta unos 0,3-1 $ con `gpt-realtime-2.1-mini` y unas 3-4 veces menos con Gemini Live. El modo escrito es mucho más barato en ambos casos.

---

## 5. Protección de datos

- Lo que el alumno escribe y, en el modo hablado, su voz se envían a la IA elegida. **OpenAI** se usa con la cuenta de la Facultad y su acuerdo de tratamiento de datos (DPA) firmado. **Gemini** se usa con su API de pago; el DPA de OpenAI no cubre a Google, y la suscripción personal Google AI Pro no sirve para este uso.
- La app **avisa al alumnado antes de empezar** y le pide no decir su nombre ni datos personales.
- Las transcripciones guardadas son anónimas por diseño, se almacenan en la base de datos de Cloudflare (D1), **no incluyen audio** y se borran solas a los 90 días. Cada práctica puede desactivar el guardado.
- El tutor de prácticas de Psicología y las apps ECOE son proyectos independientes.
- Es uso docente, fuera de la tesis ECOE-IA. Si algún día se quisiera investigar con estas prácticas, haría falta una solicitud al Comité de Ética (CEIS).

---

## 6. Instalación (solo la primera vez)

Ya está hecha para la Facultad. Estos son los pasos para repetirla.

### 6.1 Cuentas necesarias

| Cuenta | Para qué | Coste |
|---|---|---|
| OpenAI Platform | IA, opción 1 | Según uso, con tope |
| Gemini API con facturación (Google AI Studio) | IA, opción 2 | Según uso, con tope |
| Cloudflare | Servidor y base de datos | Gratis hasta 100.000 peticiones y 100.000 escrituras al día |
| GitHub | Publicar las páginas | Gratis con repositorio público |

Basta con **una** de las dos IA: si solo hay una clave configurada, solo aparece esa opción.

### 6.2 Claves de la IA
- **OpenAI:** en platform.openai.com crea un **proyecto nuevo** solo para estas apps, fija en *Limits* un presupuesto con **límite estricto**, crea una clave en *API keys* y comprueba que la cesión de datos para entrenamiento está desactivada.
- **Gemini:** en aistudio.google.com crea un proyecto y **activa la facturación** (en el nivel gratuito Google puede usar los datos). Fija un *Monthly spend cap* y crea la clave.

### 6.3 Servidor en Cloudflare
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

### 6.4 Páginas en GitHub Pages
1. En `docs/config.js`, pon la dirección del servidor (`window.ECOE_API`).
2. En el repositorio: *Settings → Pages → Deploy from a branch → `main` y carpeta `/docs` → Save*.
3. En `worker/wrangler.toml`, `ORIGENES` debe contener la dirección de GitHub Pages (`https://fmed-ab.github.io`).

### 6.5 Comprobar que funciona
Abre `https://ecoe-ia.fmed-ecoe-ia.workers.dev/api/estado`. Debe salir `{"ok":true,"version":"1-3","proveedores":["openai"]}` (o también `"gemini"`). Si `proveedores` sale vacío, falta la clave de la IA.

---

## 7. Mantenimiento

| Quiero… | Cómo |
|---|---|
| **Cambiar una clave o contraseña** | En la carpeta `worker`: `npx wrangler secret put NOMBRE` y pega el nuevo valor. Se aplica al momento |
| **Añadir Gemini más tarde** | `npx wrangler secret put GEMINI_API_KEY` |
| **Cambiar los modelos permitidos** | Edita `MODELOS_TEXTO`, `MODELOS_VOZ`, `VOCES` (OpenAI) o sus versiones `_GEMINI` en `wrangler.toml` y ejecuta `npx wrangler deploy`. El primero de cada lista es el predeterminado. Comprueba los nombres exactos en la documentación del proveedor |
| **Cambiar la conservación de conversaciones** | `DIAS_CONSERVACION` en `wrangler.toml` y `npx wrangler deploy` |
| **Cambiar los topes diarios** | Las variables `MAX_…` en `wrangler.toml` y `npx wrangler deploy` |
| **Actualizar las páginas** | Sube los archivos nuevos al repositorio. GitHub Pages los publica solo en uno o dos minutos |
| **Ver el uso y los errores** | Panel de Cloudflare → *Workers & Pages → ecoe-ia*, o la tabla de uso de la pestaña 3 |

Las variables de `wrangler.toml` no son secretas. Las claves **nunca** se escriben en archivos del repositorio: se guardan con `wrangler secret put`.

---

## 8. Si algo falla

| Síntoma | Qué mirar |
|---|---|
| La app del profesorado dice «Falta configurar la dirección del servidor» | `docs/config.js` tiene la dirección de ejemplo |
| «No se pudo contactar con el servidor» | Comprueba `/api/estado` en el servidor. Revisa que `ORIGENES` en `wrangler.toml` coincide con la dirección de GitHub Pages y vuelve a desplegar |
| «Contraseña incorrecta» | Es `CLAVE_PROFESORADO`. Cámbiala con `wrangler secret put` |
| «Sesión de profesorado caducada» | Las sesiones duran 12 horas: vuelve a entrar. Si ocurre siempre, falta el secreto `FIRMA_TOKENS` |
| Falta una IA en el selector | Falta su clave: `/api/estado` muestra qué proveedores hay |
| «OpenAI devolvió un error» o «Gemini devolvió un error» | Normalmente el nombre del modelo es incorrecto o la cuenta no tiene saldo o se ha alcanzado el tope |
| «Se ha alcanzado el límite de gasto» | Aumenta el tope en el proveedor, o espera al mes siguiente |
| «Se ha alcanzado el límite de uso de hoy» | Se superó el máximo diario de ese código. Aumenta el límite al publicar o reparte más códigos |
| El alumno no puede hablar | Leer el mensaje que muestra la app. Si es el micrófono, debe permitirlo en el navegador. Si no se puede conectar, puede que la red bloquee las llamadas de voz (sobre todo con OpenAI, que usa WebRTC): probar con otra red, con una práctica de Gemini o con el modo escrito |
| No se guardan las conversaciones | Comprueba que la práctica tenía marcado «Guardar las transcripciones» y que el alumno ha recibido al menos una respuesta |

---

## 9. Límites conocidos

- **Voz con OpenAI:** la Realtime API envía al navegador la configuración de la sesión. Un alumno con conocimientos técnicos podría leer el guion del caso. Es una práctica formativa: no uses casos de examen.
- Las transcripciones de voz las genera la IA y pueden tener errores.
- La conversación se guarda tras cada respuesta del paciente y al terminar. Si el alumno cierra la página de golpe, se intenta guardar al salir.
- La voz con Gemini usa la API de permisos temporales, que Google marca como experimental. Si cambia, habrá que adaptar la función `vozGemini` del servidor y la app del alumnado.
- Los nombres de los modelos cambian a menudo; revísalos antes de cada curso.
- Hasta ahora se ha probado con simuladores de OpenAI y Gemini. **Antes de usarlo con alumnado, haz una prueba real con cada IA.**
- Se retiran: la API de voz por turnos de OpenAI (6 de enero de 2027) y los modelos de transcripción `whisper-1` y `gpt-4o-*-transcribe` (26 de febrero de 2027). La app ya usa `gpt-transcribe`.

---

## 10. Cambios

### Versión 1-3

- Los casos generados se guardan solos y se pueden abrir, corregir, descargar y borrar (pestaña 5).
- Botón «Volver a publicar» en cada práctica.
- Modelos de Gemini: `gemini-4-carbon` sustituye a `gemini-4-argon`, y `gemini-4-live` a `gemini-live-1` (`SUSTITUTOS` en `worker/src/index.js`). Las prácticas publicadas con un modelo retirado usan el predeterminado.
- Ante «¿algún otro síntoma?», el paciente pide que se concrete en vez de enumerar síntomas.
- La app lee el sexo y la edad del paciente en el caso, solo ofrece voces de ese sexo y recomienda la más adecuada a la edad. El profesor lo confirma antes de publicar.
- `/api/estado` indica la versión del servidor.

### Versión 1.2.1

- El paciente simulado contesta a la última pregunta en lugar de recitar el guion en orden, y dice su nombre ficticio y su edad si se los preguntan. Vale también para las prácticas ya publicadas.
- El paciente ya no recibe los apartados E.3, E.6 y E.13 del guion, que son para el profesorado.
- Al publicar con Gemini, el modelo de voz que quedaba marcado por defecto era `gemini-3.8-live`.

### Versión 1.2

- Carga de PDF por apartados, acumulativa y con botón de quitar.
- Voz: aviso para permitir el micrófono, tiempo máximo y botón de cancelar. El micrófono se pide antes de abrir la conversación, así que un permiso denegado ya no gasta una de las conversaciones del día.
- Comentarios orientativos con un prompt propio (`PROMPT_RETRO` en `worker/src/index.js`, distinto del prompt de la tesis). El servidor comprueba que cada cita aparece de verdad en una pregunta del alumno; si no aparece, el ítem no cuenta como cumplido.

### Actualizar el servidor

Hay que ejecutar `npx wrangler deploy` en la carpeta `worker` o, desde el navegador, entrar en Cloudflare → *Workers & Pages → ecoe-ia → Edit code*, pegar `worker/src/index.js` y pulsar *Deploy*.

---

## 11. Estructura del repositorio

```
ecoe-ia-apps/
├─ README.md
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
