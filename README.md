# Portfolio

A personal portfolio site built with Astro (minimal template). It is a small, static, eye-comfort site with a single accent color.

## Commands

Run these from the `site/` directory:

```sh
npm install       # install dependencies
npm run dev       # local dev server at localhost:4321
npm run build     # build the production site to ./dist/
```

`npm run preview` serves the built site locally for a final check.

## Deploy

The site deploys to GitHub Pages via the GitHub Actions workflow in `.github/workflows/deploy.yml`. It runs on every push to `main` and can also be triggered manually with `workflow_dispatch`.

Setup requirements:

- The GitHub repository must be named `portfolio` under the `msaoudallah` account. This matches the configured `site: 'https://msaoudallah.github.io'` and `base: '/portfolio'` in `astro.config.mjs`, so the site is published at `https://msaoudallah.github.io/portfolio`.
- In the repository, go to **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions**.

Once configured, pushing to `main` builds the site with `withastro/action@v3` and deploys the artifact with `actions/deploy-pages@v4`.
