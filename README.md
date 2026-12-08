# the-reality-experiment

Static site for the Reality Experiment.

- Four files, no build step. The whole site is `public/`: `index.html`, `favicon.ico`, `favicon.svg`, `apple-touch-icon.png`.
- Deploys to Cloudflare Workers on push to `main`. The Worker reads `wrangler.jsonc` at the repo root and serves `public/` as its asset directory.
- The Worker name is `the-reality-experiment` and must match the `name` field in `wrangler.jsonc`.
