# smolvla-editor

Interactive companion to [Patch, Don’t Retrain](https://arxiv.org/abs/2612.10458) by Koterov et al. Use Node 24 or newer. Run `npm ci` on a fresh checkout, then `npm run dev`.

## Article

- Edit the article in `src/pages/index.mdx`, the title and credits in `src/layouts/Site.astro`, and typography in `src/styles/site.css`.
- `Grasp.astro` displays the original frames from Figure 1, embedded in `public/grasp.jpg`. The placement map in `public/outcomes.png` is from Figure 4.
- `Padding.astro` illustrates Section IV-A. `Results.astro` contains the held-out counts and mean jitter from Table I.
- The guided experiments start at `#demos`. `Align.astro` checks face alignment using a rotated rectangle. `Tune.astro` illustrates two plans with 60% retention. `Results.astro` compares reported checkpoint values. Progress resets on reload.
- The geometric and replanning exercises are simplified teaching models. The site does not run SmolVLA.

## Local preview

Run `npm run build` and `npm run preview` to preview the production site locally. The generated files live in `dist/`.

Pushing commits does not publish the site. The optional GitHub Pages workflow runs manually only.
