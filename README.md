# ECOE-IA v1-3

Apps para preparar y practicar entrevistas ECOE con un **paciente simulado por IA**, hablando o escribiendo.
Facultad de Medicina de Albacete (UCLM).

| | Abrir |
|---|---|
| **App del profesorado** | https://fmed-ab.github.io/ecoe-ia-apps/profesor/ |
| **App del alumnado** | https://fmed-ab.github.io/ecoe-ia-apps/alumno/ |

> **Es para practicar, no para evaluar.** No cuenta para la nota ni forma parte de la tesis ECOE-IA. **No uses casos de la ECOE oficial.**

**En esta guía:** [Profesorado](#profesorado) · [Alumnado](#alumnado) · [Qué IA elegir](#qué-ia-elegir) · [Gasto](#gasto) · [Privacidad](#privacidad) · [Actualizar la app](#actualizar-la-app) · [Si algo falla](#si-algo-falla)

**Otros documentos:** [historial de versiones](CAMBIOS.md) · [instalación y detalles técnicos](TECNICO.md)

---

## Profesorado

Entra con la contraseña común del profesorado. La sesión dura 12 horas.

### De principio a fin

1. **Genera el caso** (pestaña 1) o pega uno que ya tengas.
2. **Revísalo** (pestaña 2). Es obligatorio: la IA puede cometer errores clínicos.
3. **Publícalo** (pestaña 3). La app te da un código.
4. **Haz tú una entrevista de prueba** con ese código.
5. **Reparte el código** al alumnado.
6. **Lee las conversaciones** (pestaña 4).

### Pestaña 1 · Generar caso

1. Rellena los datos del caso.
2. En «Fuentes y ejemplos», carga los PDF: el capítulo del tratado, los apuntes de clase y un caso antiguo. **Mínimo 2, óptimo de 3 a 5, máximo 10**, y hasta 20 MB en total.
3. Pulsa **Montar prompt**, elige la IA y el modelo, y pulsa **Generar con la API**. Tarda varios minutos.

El caso se guarda solo en la pestaña 5.

### Pestaña 2 · Validar caso

Revisa el caso con la lista de comprobación. Busca sobre todo **[REQUIERE_VALIDACIÓN_DOCENTE]**: marca los datos que la IA no ha podido completar y que debes decidir tú.

### Pestaña 3 · Práctica del alumnado

La pestaña tiene cuatro recuadros, llamados pasos, uno debajo de otro. Para publicar bastan el 1 y el 4.

1. **Paso 1:** escribe el título, elige el curso y pega el caso completo. Debajo debe salir «Secciones detectadas: A, E, F, G, H».
2. **Paso 4:** revisa las opciones y pulsa **Publicar práctica**.

| Opción | Qué significa |
|---|---|
| Modos permitidos | Escrito, hablado o los dos |
| IA de la práctica | OpenAI o Gemini |
| Modelo de texto | Hace de paciente en el modo escrito y escribe los comentarios finales |
| Modelo de voz | Hace de paciente en el modo hablado |
| Sexo, edad y voz del paciente | Se leen del caso: **compruébalos**. Solo salen voces de ese sexo, y todas son de adulto |
| Conversaciones habladas por código y día | 3 por defecto. Sube a 20 para hacer pruebas |
| Número de códigos | 1 para todo el grupo, o varios para dar uno a cada estudiante |
| Guardar las transcripciones | Si lo desmarcas, no podrás leer las conversaciones |

En **«Prácticas publicadas»** puedes:
- **Volver a publicar:** carga el caso y sus opciones para que cambies lo que quieras. Crea otra práctica con un código nuevo.
- **Borrar:** anula sus códigos y borra también sus conversaciones.

### Pestaña 4 · Conversaciones del alumnado

Puedes leer cada entrevista con sus comentarios, descargarla, exportarlas todas a Excel (CSV) o borrarlas. Se borran solas a los 90 días.

### Pestaña 5 · Casos generados

Aquí están todos los casos generados. Puedes abrirlos, corregirlos, descargarlos, llevarlos a la pestaña 3 o borrarlos. Con **Añadir un caso propio** guardas uno que ya tenías. Los ve todo el que tenga la contraseña del profesorado, y no caducan.

---

## Alumnado

1. Abre la app con **Chrome, Edge o Firefox** y escribe el código que te ha dado tu profesor.
2. Lee el aviso de privacidad, marca la casilla y lee la situación del caso.
3. Elige **Hablar** o **Escribir**. Para hablar, permite el micrófono cuando el navegador lo pida. Mejor en un sitio tranquilo y con auriculares.
4. Haz la entrevista. Además de preguntar, puedes decir o escribir:

| Orden | Qué pasa |
|---|---|
| «**Exploro** el abdomen» | Recibes los hallazgos de esa exploración |
| «**Solicito** un electro» | Recibes el resultado de esa prueba |
| «**Fin**» | Termina la entrevista |

5. Pulsa **Terminar y pedir comentarios** para saber qué preguntaste, qué te faltó y cómo mejorar. **No es una nota.**

---

## Qué IA elegir

Con **Gemini**, que es la combinación recomendada para empezar:

| | Recomendado | Alternativa |
|---|---|---|
| Modelo de voz | `gemini-4-live` | `gemini-3.8-live` |
| Modelo de texto | `gemini-3.8-flash` | `gemini-4-carbon`, unas 2,7 veces más caro |

Para comparar dos opciones, publica el mismo caso dos veces y haz las mismas preguntas. Los modelos cambian a menudo: revísalos antes de cada curso.

---

## Gasto

Cada uso se paga a OpenAI o a Google. Estimación con Gemini (enero de 2027), pendiente de confirmar con el gasto real:

| Uso | Flash | Carbon |
|---|---|---|
| Entrevista escrita de 30 preguntas, con comentarios | 0,45 $ | 1,20 $ |
| Comentarios de una entrevista hablada | 0,03 $ | 0,09 $ |

En la entrevista hablada hay que **sumar la voz**, que se cobra aparte: entre unos céntimos y cerca de 1 $ por 10 minutos.

**Pon siempre un tope mensual.** En Gemini, en [AI Studio](https://aistudio.google.com/spend) (se aplica con unos 10 minutos de retraso). En OpenAI, en *Project settings → Limits*, con límite estricto.

---

## Privacidad

- Lo que el alumno escribe o dice se envía a la IA elegida. La app le avisa antes de empezar y le pide que no dé datos personales.
- **No se guarda el audio**, solo el texto, identificado por el código y, si el alumno quiere, un nombre.
- La Facultad tiene firmado con OpenAI un acuerdo de tratamiento de datos. **Ese acuerdo no cubre a Google (Gemini).**
- Para investigar con estas conversaciones haría falta una solicitud al Comité de Ética (CEIS).

---

## Actualizar la app

La app tiene dos partes, y **las dos deben tener la misma versión**:

| Parte | Dónde está | Cómo se actualiza |
|---|---|---|
| Servidor | Cloudflare | A mano, como se explica abajo |
| Páginas | GitHub | Solas, al pulsar **Merge pull request** |

**Actualizar el servidor, sin instalar nada:**
1. Abre [`worker/src/index.js`](worker/src/index.js) y pulsa el botón de copiar (*Copy raw file*).
2. En [Cloudflare](https://dash.cloudflare.com), entra en **ecoe-ia → Edit code**.
3. Borra el código de `index.js`, pega el nuevo y pulsa **Deploy**.
4. Comprueba la [versión del servidor](https://ecoe-ia.fmed-ecoe-ia.workers.dev/api/estado): debe poner `"version":"1-3"`.
5. Recarga la app con **Ctrl+F5**.

**Cambiar una clave de la IA:** en Cloudflare, **ecoe-ia → Settings → Variables and Secrets**. En `GEMINI_API_KEY` u `OPENAI_API_KEY`, pulsa editar y después **Rotate**, pega la clave nueva y pulsa **Deploy**. No escribas nunca una clave en GitHub, en un correo ni en un chat.

---

## Si algo falla

| Qué ves | Qué hacer |
|---|---|
| «Se ha alcanzado el límite de uso de hoy» | Es el tope de la app, no de la IA. Espera a mañana o vuelve a publicar con más conversaciones por día |
| «API key not valid» | La IA rechaza la clave. Comprueba que sigue activa o cámbiala (ver [Actualizar la app](#actualizar-la-app)) |
| El modelo no está disponible | Vuelve a publicar la práctica con otro modelo |
| No conecta al hablar | Permite el micrófono en el navegador. Si sigue igual, prueba otra red, otra IA o el modo escrito |
| No aparece la situación del caso | Falta la sección A. Vuelve a publicar con el caso completo |
| No deja publicar el modo hablado | Indica el sexo del paciente |
| El paciente contesta algo raro | Descarga la entrevista y prueba con otro modelo de voz |
| No sale una conversación | La práctica debe tener marcado «Guardar las transcripciones» |
| No aparecen las novedades | Recarga con Ctrl+F5 y comprueba la versión del servidor |

Para otros problemas, consulta la [documentación técnica](TECNICO.md).
