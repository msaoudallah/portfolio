# AGENTS.md - Site Conventions

- Astro minimal setup: keep it static and dependency-light. Do not add extra dependencies without approval.
- Design is eye-comfort: one accent color `#3E6B5C`; the full palette lives as CSS variables in `src/styles/global.css`.
- Reuse those CSS variables instead of hardcoding colors anywhere in `src/`.
- Prefer calm typography, generous spacing, and soft borders over bright or dense styling.
- Support `prefers-color-scheme: dark` through the existing variable overrides.
- Content lives in `src/pages` and `src/components`; static assets go in `public/`.
- Run `npm run build` from `site/` before finishing any change; the build must pass.
- Deployment is GitHub Pages via `.github/workflows/deploy.yml`; base is `/portfolio`, site is `https://msaoudallah.github.io`.
- Future blog content will live in `src/content` later; do not create content collections prematurely.
- Keep changes scoped to this `site/` folder and preserve the scaffold's plain structure.
