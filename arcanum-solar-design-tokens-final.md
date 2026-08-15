# Arcanum Solar — Design Tokens (v2, paleta cálida — reemplaza v1 azul)

## Primitive Tokens — Color
| Token | Hex | Uso |
|---|---|---|
| canvas/warm-base | #FAF8F5 | Fondo base cálido tipo papel editorial |
| canvas/paper-overlay | #F2ECE1 | Superficie de tarjetas y contenedores |
| ink/primary-indigo | #0A1D37 | Títulos, texto CTA sobre dorado |
| ink/secondary-slate | #2C405E | Texto secundario, subtítulos |
| ink/muted-blue | #5B7394 | Metadatos, captions, notas al pie |
| border/subtle-gold | #D8BF88 | Borde fino 0.5–1px, geometría sagrada |
| gold/light-beam | #F5E5C9 | Punto de luz alta |
| gold/mid-satin | #C5A059 | Tono medio, oro viejo |
| gold/deep-shadow | #8E6B23 | Sombra profunda, volumen metálico |

Nota: no hay token de fondo oscuro. Se evaluó y descartó explícitamente
mantener Abismo #1B2B41 como excepción — la referencia visual de marca
usa índigo solo como acento/texto sobre canvas claro, nunca como fondo
de página. Decisión tomada 2026-08-15.

## Semantic Tokens
| Token | Alias de | Hex |
|---|---|---|
| surface/page | canvas/warm-base | #FAF8F5 |
| surface/card | canvas/paper-overlay | #F2ECE1 |
| text/primary | ink/primary-indigo | #0A1D37 |
| text/secondary | ink/secondary-slate | #2C405E |
| text/muted | ink/muted-blue | #5B7394 |
| border/sacred | border/subtle-gold | #D8BF88 |
| text/on-gold | ink/primary-indigo | #0A1D37 |

## Paint Styles — Gradientes
### Metallic_Gold_Linear (acentos, divisores, marcos)
Linear 135° — #F5E5C9 (0.0) → #C5A059 (0.5) → #8E6B23 (1.0)

### Metallic_Gold_Badge (botones píldora, CTA)
Linear 90° — #EAD5A8 (0.0) → #C5A059 (0.48) → #A07B2D (1.0)
Texto sobre este gradiente: SIEMPRE text/on-gold (#0A1D37) — blanco
no pasa contraste WCAG AA en el tramo medio del gradiente.

## Pendientes (mencionados pero sin valor definido — no inventar)
- Azul claro/celeste opcional para fondos: sin hex asignado.
- Token de sombra derivado de ink/primary-indigo en RGBA: sin valor.

## Text Styles (confirmados por inventario de fuentes real)
| Estilo | Fuente |
|---|---|
| Display H1–H3 | Higuen |
| Body Lead/Regular/Caption | Inter |
| Button CTA | TT Ramillas Trl Bold |
| Accent Quote | Parslay |
Nota: el nombre de familia real es "TT Ramillas Trl", no "TT Ramillas"
(alias del @font-face en tokens.css).
