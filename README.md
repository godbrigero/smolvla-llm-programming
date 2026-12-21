# smolvla-editor

Interactive companion to [Patch, Don’t Retrain](https://arxiv.org/abs/2612.10458) by Koterov et al. Use Node 24 or newer. Run `npm ci` on a fresh checkout, then `npm run dev`.

## Article

- Edit the article in `src/pages/index.mdx`, the title and credits in `src/layouts/Site.astro`, and typography in `src/styles/site.css`.
- `Grasp.astro` displays the original frames from Figure 1, embedded in `public/grasp.jpg`. The placement map in `public/outcomes.png` is from Figure 4.
- `Padding.astro` illustrates Section IV-A. `Results.astro` contains the reserved-suite success counts from Table I and the original-to-final jitter comparison reported in the results text.
- The edit illustrations start at `#demos`: `Align.astro` illustrates the orientation target, `Tune.astro` illustrates why the agent reduced a repeated correction, and `Padding.astro` shows the removed noisy inputs and recorded metrics. `Results.astro` separately lets readers explore cumulative checkpoint results.
- Each case explains the failure, diagnostic evidence, weight edit, and rollout check before its illustration. The geometric and replanning illustrations are simplified teaching models; the site does not run SmolVLA.

## Local preview

Run `npm run build` and `npm run preview` to preview the production site locally. The generated files live in `dist/`.

Pushing commits does not publish the site. The optional GitHub Pages workflow runs manually only.
