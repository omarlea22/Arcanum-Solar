# Spec 02 — Design Tokens
**Área:** Foundations
**Status:** Ready to implement
**Fecha:** 29/04/2026

---

## Objetivo

Definir los tokens de diseño oficiales de Arcanum Solar para ser implementados
en src/styles/tokens.css como variables CSS nativas. Estos tokens son la única
fuente de verdad para color, tipografía y sombras en todo el proyecto.

---

## Tokens de Color

### 🌅 Paleta Cálida (Crema / Dorado / Índigo)

> Fuente de verdad: `arcanum-solar-design-tokens-final.md`

| Token | Valor | Uso |
|-------|-------|-----|
| --color-canvas-warm-base     | #FAF8F5 | Fondo base cálido tipo papel editorial |
| --color-canvas-paper-overlay | #F2ECE1 | Superficie de tarjetas y contenedores |
| --color-ink-primary-indigo   | #0A1D37 | Títulos, texto CTA sobre dorado |
| --color-ink-secondary-slate  | #2C405E | Texto secundario, subtítulos |
| --color-ink-muted-blue       | #5B7394 | Metadatos, captions, notas al pie |
| --color-border-subtle-gold   | #D8BF88 | Borde fino 0.5–1px, geometría sagrada |
| --color-gold-light-beam      | #F5E5C9 | Punto de luz alta |
| --color-gold-mid-satin       | #C5A059 | Tono medio, oro viejo |
| --color-gold-deep-shadow     | #8E6B23 | Sombra profunda, volumen metálico |

#### Tokens Semánticos

| Token | Alias de | Hex resuelto |
|-------|----------|--------------|
| surface/page    | canvas/warm-base     | #FAF8F5 |
| surface/card    | canvas/paper-overlay | #F2ECE1 |
| text/primary    | ink/primary-indigo   | #0A1D37 |
| text/secondary  | ink/secondary-slate  | #2C405E |
| text/muted      | ink/muted-blue       | #5B7394 |
| border/sacred   | border/subtle-gold   | #D8BF88 |
| text/on-gold    | ink/primary-indigo   | #0A1D37 |

### Fondo y Neutros

| Token | Valor | Uso |
|-------|-------|-----|
| --color-canvas-warm-base | #FAF8F5 | Fondo base — papel crema |
| --color-ink-primary-indigo | #0A1D37 | Texto principal (no negro puro) |

---

## Tokens de Tipografía

| Token | Valor |
|-------|-------|
| --font-display   | 'TT Ramillas', serif |
| --font-body      | 'Inter Variable', sans-serif |
| --font-accent    | 'Parslay', cursive |
| --font-sub       | 'Higuen Serif', serif |

### Escala de tamaños

| Token | Valor | Uso |
|-------|-------|-----|
| --text-xs   | 12px | Captions, pies de imagen |
| --text-sm   | 14px | Datos secundarios |
| --text-base | 16px | Cuerpo principal |
| --text-lg   | 18px | Cuerpo destacado |
| --text-xl   | 24px | H3 — Higuen Serif |
| --text-2xl  | 32px | H2 — TT Ramillas |
| --text-3xl  | 48px | H1 — TT Ramillas Bold |
| --text-hero | 64px | Hero display |

---

## Tokens de Sombra

> ❌ NUNCA usar sombra negra #000000
> ✅ Siempre usar la sombra del área activa con opacidad 10–25%

| Token | Valor |
|-------|-------|
| --shadow-astrologia | 0 4px 16px rgba(27, 43, 65, 0.15) |
| --shadow-bloom      | 0 0 32px rgba(212, 175, 55, 0.20) |

---

## Criterios de Aceptación

- [ ] Archivo tokens.css creado en src/styles/
- [ ] Todas las variables CSS definidas bajo :root
- [ ] Las fuentes apuntan a los archivos en assets/brand/fonts/
- [ ] No existe ningún valor #000000 ni #ffffff puro en el proyecto
- [ ] El fondo base --color-canvas-warm-base está aplicado en el body.
