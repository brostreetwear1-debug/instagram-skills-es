# Instagram Skills en espaÃ±ol para Claude Code

8 skills de [Claude Code](https://claude.com/claude-code) para que emprendedores y pequeÃ±as marcas de habla hispana planifiquen y escriban su contenido de Instagram sin pagar herramientas cerradas.

| Comando | QuÃ© hace |
|---|---|
| `/ig-profile` | Arma el perfil de tu marca (quÃ© vendÃ©s, pÃºblico, tono) y optimiza bio, destacadas y enlace |
| `/ig-plan` | Calendario de contenido semanal o mensual con formatos, ganchos y horarios |
| `/ig-carrusel` | Carrusel slide por slide: texto, indicaciones visuales, caption y hashtags |
| `/ig-history` | Secuencias de historias con stickers interactivos y llamado a la acciÃ³n |
| `/ig-reply` | Respuestas a comentarios |
| `/ig-dm` | Respuestas a mensajes directos y plantillas de respuestas rÃ¡pidas |
| `/ig-repurpose` | Convierte un contenido en varios formatos (reel, carrusel, historias) |
| `/ig-audit` | AuditorÃ­a de una cuenta con plan de mejoras priorizado |

## InstalaciÃ³n

CopiÃ¡ las carpetas de `skills/` a tu carpeta de skills de Claude Code:

- macOS / Linux: `~/.claude/skills/`
- Windows: `%USERPROFILE%\.claude\skills\`

```bash
git clone https://github.com/brostreetwear1-debug/instagram-skills-es
cp -r instagram-skills-es/skills/ig-* ~/.claude/skills/
```

## CÃ³mo se usa

1. CorrÃ© `/ig-profile` una vez. Te hace preguntas sobre tu marca y guarda las respuestas en `~/.claude/ig-marca.md` (queda solo en tu computadora).
2. Todas las demÃ¡s skills leen ese archivo, asÃ­ que el contenido sale con el tono y los datos de tu marca.
3. PedÃ­ lo que necesites: `/ig-plan semana de lanzamiento`, `/ig-carrusel 5 errores al elegir zapatillas`, etc.

## Licencia

MIT
