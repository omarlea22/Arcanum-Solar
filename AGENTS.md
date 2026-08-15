# Code Review Rules — Arcanum Solar

## Stack
- React + Vite + Tailwind CSS v4
- Functional components only, named exports

## JavaScript / JSX
- Use const/let, never var
- Prefer named exports over default exports
- No unused variables or imports

## React
- Functional components only
- Props destructured inline
- No inline styles — use Tailwind classes or CSS tokens

## Design System
- Colors only via CSS variables from `src/styles/tokens.css`
- Never use raw hex values in components
- Background base: always `--color-canvas-warm-base`, never white or black
- Shadows: use `--shadow-astrologia` (never `#000000`)
- Single unified brand palette — the warm palette (crema/dorado/índigo) defined in `arcanum-solar-design-tokens-final.md`. "Astrología" is the product vertical, not the color system name — no legacy Herbolaria/Cuántica tokens in new code
