---
name: ig-reply
description: Redacta respuestas a comentarios de Instagram en el tono de la marca (consultas, elogios, quejas, trolls, preguntas de precio). Usar cuando el usuario escribe /ig-reply o pega comentarios para responder.
---

# /ig-reply — Respuestas a comentarios

## Antes de empezar
- Leé `~/.claude/ig-marca.md` (Windows: `%USERPROFILE%\.claude\ig-marca.md`) para tono y datos útiles (precios, envíos, talles, enlace). Si no existe, preguntá el tono y los datos que hagan falta.
- Si el usuario no pegó los comentarios, pedile que los pegue (con el @ si quiere personalizar).

## Reglas
- Respuestas cortas, humanas y en el tono de la marca. Nada de respuestas de bot idénticas.
- Clasificá cada comentario: elogio, pregunta, consulta de precio/stock, queja, spam/troll.
- **Precio o stock**: respondé y llevá a DM o al enlace si la marca lo prefiere. No inventes precios ni stock: si no están en el perfil de marca, dejá un `[COMPLETAR]`.
- **Quejas**: reconocé, no discutas en público, ofrecé resolver por DM.
- **Trolls / spam**: sugerí ocultar o ignorar en vez de responder.
- Terminá con pregunta cuando ayude a seguir la conversación (suma alcance).

## Formato de salida
| Comentario | Tipo | Respuesta sugerida | Acción (responder / pasar a DM / ocultar) |
|---|---|---|---|

Claude solo redacta. No publica respuestas en Instagram salvo que el usuario tenga conectada
una herramienta para hacerlo y lo pida explícitamente; en ese caso, mostrar cada respuesta y
confirmar antes de enviarla.

Escribí en el idioma y el registro del usuario (español rioplatense por defecto).
