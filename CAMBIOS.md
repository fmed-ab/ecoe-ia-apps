# ECOE-IA · Historial de versiones

**Cómo se numeran.** En «v1-3», el 1 es la versión de la app y cambia solo si se rehace. El 3 sube con cada grupo de mejoras. Si solo se corrige un fallo, se añade un tercer número (v1-3-1). Los prompts tienen su propia numeración (por ejemplo, prompt de casos v3.1).

## Versión 1-3

- Los casos generados se guardan solos y se pueden abrir, corregir, descargar y borrar (pestaña 5).
- Botón «Volver a publicar» en cada práctica.
- Modelos de Gemini: `gemini-4-carbon` sustituye a `gemini-4-argon`, y `gemini-4-live` a `gemini-live-1` (`SUSTITUTOS` en `worker/src/index.js`). Las prácticas publicadas con un modelo retirado usan el predeterminado.
- Ante «¿algún otro síntoma?», el paciente pide que se concrete en vez de enumerar síntomas.
- La app lee el sexo y la edad del paciente en el caso, solo ofrece voces de ese sexo y recomienda la más adecuada a la edad. El profesor lo confirma antes de publicar.
- `/api/estado` indica la versión del servidor.

## Versión 1.2.1

- El paciente simulado contesta a la última pregunta en lugar de recitar el guion en orden, y dice su nombre ficticio y su edad si se los preguntan. Vale también para las prácticas ya publicadas.
- El paciente ya no recibe los apartados E.3, E.6 y E.13 del guion, que son para el profesorado.
- Al publicar con Gemini, el modelo de voz que quedaba marcado por defecto era `gemini-3.8-live`.

## Versión 1.2

- Carga de PDF por apartados, acumulativa y con botón de quitar.
- Voz: aviso para permitir el micrófono, tiempo máximo y botón de cancelar. El micrófono se pide antes de abrir la conversación, así que un permiso denegado ya no gasta una de las conversaciones del día.
- Comentarios orientativos con un prompt propio (`PROMPT_RETRO` en `worker/src/index.js`, distinto del prompt de la tesis). El servidor comprueba que cada cita aparece de verdad en una pregunta del alumno; si no aparece, el ítem no cuenta como cumplido.

## Versión 1.1

- Elección entre OpenAI y Gemini.
- Las conversaciones del alumnado se guardan y el profesorado puede leerlas.

## Versión 1.0

- Primera versión de las apps del profesorado y del alumnado.
