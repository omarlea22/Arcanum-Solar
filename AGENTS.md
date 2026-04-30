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
- Background base: always `--color-paper`, never white or black
- Shadows: use area-specific variables (`--shadow-herbolaria`, `--shadow-astrologia`, `--shadow-cuantica`)
- Palettes must not mix across areas (Herbolaria, Astrología, Cuántica)
