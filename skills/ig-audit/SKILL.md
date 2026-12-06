---
name: ig-audit
description: Hace una auditoría de una cuenta de Instagram (perfil, contenido, formatos, ganchos, interacción, competencia) y entrega un plan de mejoras priorizado. Usar cuando el usuario escribe /ig-audit o pide revisar, analizar o auditar una cuenta de Instagram.
---

# /ig-audit — Auditoría de cuenta

## Antes de empezar
- Leé `~/.claude/ig-marca.md` (Windows: `%USERPROFILE%\.claude\ig-marca.md`) para objetivo y público.
- Conseguí la información de la cuenta. En orden de preferencia:
  1. Lo que el usuario pegue o mande en capturas: bio, últimas 9 a 12 publicaciones, estadísticas (alcance, cuentas alcanzadas, guardados, compartidos, seguidores ganados).
  2. Si hay herramientas para leer la web (Firecrawl o Playwright), intentá leer el perfil público. Instagram suele bloquear o pedir login: si pasa, decilo y pedí capturas. No intentes saltear el login.
- No inventes números. Si falta un dato, marcá la conclusión como estimada o pedila.

## Qué revisar
1. **Perfil**: nombre buscable, bio (qué, para quién, CTA), enlace, destacadas, foto.
2. **Contenido**: mezcla de formatos, pilares, coherencia visual, calidad de los ganchos y portadas.
3. **Rendimiento** (si hay datos): qué publicaciones funcionaron mejor y por qué; frecuencia.
4. **Interacción**: respuestas a comentarios, uso de stories y stickers, CTA.
5. **Competencia**: comparar con 2 o 3 referencias del perfil de marca (qué hacen que funciona).

## Formato de salida
- **Resumen en 3 líneas**: estado general y la oportunidad más grande.
- **Puntaje por área** (1 a 5) con una frase de por qué.
- **Lo que funciona** (mantener).
- **Plan de acción priorizado**: 5 a 8 acciones, ordenadas por impacto y esfuerzo, cada una concreta y con la skill que ayuda (`/ig-profile`, `/ig-plan`, `/ig-carrusel`, `/ig-history`, `/ig-repurpose`).
- **Próximas 2 semanas**: qué hacer primero.

Escribí en el idioma y el registro del usuario (español rioplatense por defecto).
