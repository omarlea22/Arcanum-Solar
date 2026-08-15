# ARCANUM SOLAR — Master Context
**Status:** Alpha / Project Launch 2026
**Lead Developer:** Claude Code (Technical Execution)

---

## 1. Visión y Propósito

**Marca:** Arcanum Solar
**Misión:** Portal de autoconocimiento centrado en Astrología, bajo la guía de Hasmalion.
**Filosofía:** Mediumnidad de Irradiación — Ser un faro de luz soberano, no una esponja emocional.

---

## 2. Identidad Visual — "Misticismo Artesanal"

**Técnica:** Delineado nítido a mano (Ink Line) + Lavados de acuarela orgánica
**Acabado:** Tacto de papel de arte antiguo (crema), acojinado y humano
**Aura:** Resplandor difuso (Bloom) que emana desde detrás de símbolos nítidos
**Fondo base:** #FAF8F5 (canvas/warm-base, paleta cálida) — NUNCA blanco puro, NUNCA negro
**Sombras:** NUNCA usar #000000 — usar siempre la sombra de la paleta del área activa

### Área Visual — Astrología y Navegación (Paleta Cálida)
Estilo: Infografía estadística mística. Cartas astrales y mapas de navegación.
- Valores de color: ver `arcanum-solar-design-tokens-final.md` (fuente de verdad de color, paleta cálida crema/dorado/índigo)

### Tipografía Oficial

| Fuente | Rol | Límite |
|--------|-----|--------|
| TT Ramillas | Títulos, voz principal, capitulares | Sin límite |
| Inter Variable | Cuerpo, datos, UI | Sin límite |
| Parslay | Acentuación caligráfica | Máx. 3 palabras |
| Higuen Serif | Display alternativo, subsecciones | Con moderación |

---

## 3. Stack Técnico

- React + Vite + Tailwind CSS v4
- Claude Code (CLI) — ejecución técnica principal
- Hosting: Framer (al final del proyecto)
- Dominio: codigossolares.com (migración al cierre)

---

## 4. Prioridad 1 — Landing Page

**Hero:** Alquimia Solar — Entrada al portal
**Sección principal:** Taller "Despierta tu Don" (4 Módulos)
- El Despertar
- Higiene Psíquica
- Canalización Segura
- Integración 3D

---

## 5. Decisiones Registradas

- 24/04/2026: Estructura SDD creada en C:\Projects\arcanum-solar
- 24/04/2026: Sin plugin de Figma — flujo vía Claude Code directo
- 24/04/2026: gentle-ai y engram postponed — arranque manual limpio
- 29/04/2026: Design System actualizado — "Misticismo Artesanal" reemplaza identidad anterior
- 29/04/2026: Paleta tripartita definida (Herbolaria / Astrología / Cuántica)
- 29/04/2026: Tipografía oficial confirmada — TT Ramillas, Inter Variable, Parslay, Higuen Serif
- 29/04/2026: Fondo base = papel crema. Regla de sombras sin negro activa.

---

## 6. Sistema de Logo
- 8 variantes aprobadas el 29/04/2026
- Composición: símbolo solar + ARCANUM SOLAR en TT Ramillas MAYÚSCULAS + doble línea separadora
- Fondo base oficial: #FFFDE7 (papel crema) — presente en 6 de 8 variantes
- Sin excepción de fondo oscuro — un único canvas claro (#FAF8F5) para todo el proyecto. (Decisión revertida el 2026-08-15: se había considerado mantener Abismo #1B2B41, se descartó tras revisar la referencia visual de marca.)
- TT Ramillas Initials: reservada para contenido premium/especial dentro de Astrología — caso de uso específico aún sin definir. NUNCA en el logo.

### Estado real de assets (actualizado 2026-08-14)

**Carpeta:** `assets/brand/logos/` (`svg/` y `png/`)

- **Uso actual autorizado:** `Arcanum_Solar_Simbolo_*` (Black/Original/White, svg+png) — ícono/isotipo solo, sin texto. Renombrados desde el naming viejo "Código Solares" el 2026-08-14 (commit `0c0a340`).
- Los 18 archivos viejos (`Horizontal_*`, `Secundario_*`, sin sufijo, naming "Logo Código Solares") fueron **eliminados** del repo en el mismo commit. Recuperables del historial de git si hiciera falta, pero no usar.
- **Pendientes de exportar (no existen archivos aún):** las 8 variantes originales descritas en `logo-variants-guide.md` — `Arcanum_Solar_Original`, `Arcanum_Solar_Black`, `Arcanum_Solar_Verde`, `Arcanum_Solar_Rojo`, `Arcanum_Solar_Astro_Night`, `Arcanum_Solar_Astro_Day`, `Arcanum_Solar_Cosmos`, `Arcanum_Solar_Papel`. Las 8 siguen siendo válidas como paleta de marca (2-3 principales, el resto secundarias) — ninguna se descarta. La guía es la única referencia escrita del naming — no borrar ni mover.
- El logotipo con el nombre "Arcanum Solar" (wordmark) se producirá más adelante y podrá aparecer solo o acompañado del isotipo según el contexto.

## 7. Roadmap — Reestructuración de Identidad (iniciado 2026-08-14)

1. ✅ Limpieza de carpetas completada (commit `0c0a340`, local, no pusheado): logos viejos eliminados, `Símbolo_*` renombrados a `Arcanum_Solar_Simbolo_*`, carpetas scaffold (`assets/fonts`, `assets/images`, `assets/logos`) eliminadas.
2. 🔜 Inyectar design tokens en Figma vía Claude Code.
3. 🔜 Checkpoint visual — revisar variables/estilos creados en Figma.
4. 🔜 Exportar los 8 logos `Arcanum_Solar_*` según `logo-variants-guide.md`.
5. 🔜 Producir el logotipo con el nombre "Arcanum Solar" (wordmark).
6. 🔜 Iniciar construcción de componentes (Fase B/C del flujo original).
