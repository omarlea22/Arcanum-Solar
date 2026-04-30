# CLAUDE.md — Instrucciones del Proyecto
> Este archivo se lee automáticamente en cada sesión. Es la fuente de
> verdad operativa para Claude Code en el proyecto Arcanum Solar.

---

## Proyecto
**Nombre:** Arcanum Solar
**Tipo:** Landing page + portal de autoconocimiento
**Stack:** React + Vite + Tailwind CSS v4
**Ruta local:** C:\Projects\arcanum-solar

---

## Contexto y memoria
- Leer `ARCANUM_CONTEXT.md` al inicio de cada sesión
- Leer `specs/02-design-tokens.md` antes de tocar cualquier color o fuente
- Leer `src/styles/tokens.css` antes de escribir cualquier CSS
- Registrar decisiones importantes en `docs/decisions.md` con fecha

---

## Reglas de diseño inamovibles

1. **Fondo base siempre:** `--color-paper` (`#FFFDE7`) — nunca blanco puro, nunca negro
2. **Sombras:** NUNCA `#000000` — usar siempre la sombra del área activa
   - Herbolaria → `--shadow-herbolaria`
   - Astrología → `--shadow-astrologia`
   - Cuántica → `--shadow-cuantica`
3. **Parslay:** máximo 3 palabras en cualquier contexto, nunca en párrafos
4. **Las tres paletas NO se mezclan entre áreas** — cada sección usa su sistema cromático propio
5. **Efecto Bloom:** usar `--shadow-bloom` para el aura detrás de símbolos y logos

---

## Arquitectura de archivos

```
arcanum-solar/
├── CLAUDE.md                  ← este archivo
├── ARCANUM_CONTEXT.md         ← visión, identidad, decisiones
├── specs/
│   ├── 01-init.md
│   ├── 02-design-tokens.md    ← tokens oficiales
│   └── 03-landing-hero.md     ← próximo a redactar
├── docs/
│   └── decisions.md
├── src/
│   ├── components/            ← componentes React
│   └── styles/
│       └── tokens.css         ← variables CSS — importar en main.jsx
└── assets/
    └── brand/
        ├── fonts/             ← TT Ramillas, Inter, Parslay, Higuen Serif
        ├── logos/             ← 4 versiones × 3 colores (PNG + SVG)
        └── social/            ← 8 imágenes de perfil
```

---

## Workflow SDD

1. Toda feature nueva empieza con una spec en `specs/`
2. Claude Code lee la spec y ejecuta
3. Decisiones relevantes se registran en `docs/decisions.md`
4. Sin spec → sin código

---

## Próximos pasos pendientes

- [ ] Ejecutar `npm create vite@latest . -- --template react`
- [ ] Instalar Tailwind CSS v4
- [ ] Importar `tokens.css` en `main.jsx`
- [ ] Redactar `specs/03-landing-hero.md`
- [ ] Construir el componente Hero
