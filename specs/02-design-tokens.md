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

### 🌿 Herbolaria (Verde & Rojo)

| Token | Valor | Uso |
|-------|-------|-----|
| --color-green-50  | #F1F6F2 | Luces máximas, reflejo en hojas |
| --color-green-100 | #D0E1D4 | Lavado de acuarela base |
| --color-green-300 | #A3C1AA | Pétalos suaves, sombras luz |
| --color-green-500 | #7A9461 | **Color base** |
| --color-green-700 | #566A45 | Sombras medias |
| --color-green-900 | #2D3E2F | Sombras profundas, trazo de tinta |
| --color-red-50    | #FEF5F5 | Luces máximas |
| --color-red-100   | #FCE8E8 | Lavado acuarela |
| --color-red-300   | #E89B9B | Pétalos suaves |
| --color-red-500   | #A52A2A | **Color base** |
| --color-red-700   | #7D2020 | Sombras medias |
| --color-red-900   | #4F1414 | Sombras profundas |

### 🧭 Astrología (Azul Celestial)

| Token | Valor | Uso |
|-------|-------|-----|
| --color-blue-50  | #F0F9FF | Bruma estelar |
| --color-blue-100 | #E0F2F7 | Acuarela cielos diurnos |
| --color-blue-300 | #A5D8EB | Mar en calma |
| --color-blue-500 | #4A90E2 | **Color base** |
| --color-blue-700 | #2C5A8E | Sombras profundidad marina |
| --color-blue-950 | #1B2B41 | El Abismo, tinta glifos |

### 🕸️ Cuántica (Dorado & Blanco Malla)

| Token | Valor | Uso |
|-------|-------|-----|
| --color-gold-50  | #FFFDE7 | Nodos de luz, bioenergía |
| --color-gold-100 | #FFF9C4 | Brillo de la malla etérica |
| --color-gold-300 | #F9E79F | Conexiones entre nodos |
| --color-gold-500 | #D4AF37 | **Color base — Pan de Oro** |
| --color-gold-700 | #A6892C | Sombras geometría sagrada |
| --color-gold-950 | #7D6608 | Bronce Antiguo, profundidad |

### Fondo y Neutros

| Token | Valor | Uso |
|-------|-------|-----|
| --color-paper    | #FFFDE7 | Fondo base — papel crema |
| --color-ink      | #1A1A1A | Texto principal (no negro puro) |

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
| --shadow-herbolaria | 0 4px 16px rgba(45, 62, 47, 0.15) |
| --shadow-astrologia | 0 4px 16px rgba(27, 43, 65, 0.15) |
| --shadow-cuantica   | 0 4px 16px rgba(125, 102, 8, 0.15) |
| --shadow-bloom      | 0 0 32px rgba(212, 175, 55, 0.20) |

---

## Criterios de Aceptación

- [ ] Archivo tokens.css creado en src/styles/
- [ ] Todas las variables CSS definidas bajo :root
- [ ] Las fuentes apuntan a los archivos en assets/brand/fonts/
- [ ] No existe ningún valor #000000 ni #ffffff puro en el proyecto
- [ ] El fondo base --color-paper está aplicado en el body
