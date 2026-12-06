---
name: ig-profile
description: Arma o actualiza el perfil de marca de Instagram (qué vende, público, tono, pilares de contenido) y optimiza bio, nombre, destacadas y enlace. Usar cuando el usuario escribe /ig-profile, quiere configurar su marca para Instagram o mejorar su perfil.
---

# /ig-profile — Perfil de marca y optimización del perfil

Todas las skills `ig-*` leen el perfil de marca guardado en `~/.claude/ig-marca.md`
(en Windows: `%USERPROFILE%\.claude\ig-marca.md`). Esta skill lo crea o lo actualiza.

## Paso 1: Leer lo que ya existe
- Si `~/.claude/ig-marca.md` existe, leelo y preguntá solo lo que falte o haya cambiado.
- Si el usuario pasa un @usuario o enlace de Instagram y hay una herramienta para leer la web
  (Firecrawl o Playwright), intentá leer el perfil público. Si no se puede, pedí que pegue la bio
  actual y una captura.

## Paso 2: Preguntar (máximo 6 preguntas, todas juntas)
1. Nombre de la marca y @ de Instagram.
2. Qué vende o qué ofrece, rango de precios y dónde se compra (web, DM, tienda física).
3. Público ideal: edad, ciudad o país, intereses.
4. Tono de voz: por ejemplo cercano, callejero, premium, divertido. Palabras que sí y que no.
5. 3 a 5 marcas o cuentas de referencia o competencia.
6. Objetivo principal ahora: seguidores, ventas, comunidad o lanzamiento.

## Paso 3: Guardar `~/.claude/ig-marca.md`
Usá esta estructura:

```markdown
# Marca: <nombre> (@usuario)
Actualizado: <fecha>
## Qué vende
## Público ideal
## Tono de voz
- Sí: ...
- No: ...
## Pilares de contenido (3–5)
## Referencias / competencia
## Objetivo actual
## Datos útiles (enlace de compra, envíos, talles, horarios, preguntas frecuentes)
```

## Paso 4: Optimizar el perfil
Entregá:
- **Nombre del perfil**: 2 opciones con palabra clave buscable (el campo nombre aparece en la búsqueda).
- **Bio**: 3 opciones de hasta 150 caracteres. Cada una dice qué es, para quién y una llamada a la acción. Indicá el conteo de caracteres de cada una.
- **Enlace**: qué poner (tienda, Linktree, WhatsApp) y por qué.
- **Destacadas**: 4 a 6 nombres cortos + qué va en cada una (ej: Drops, Talles, Envíos, Clientes, Lookbook).
- **Foto de perfil**: recomendación concreta.

Escribí en el idioma y el registro del usuario (español rioplatense por defecto).
