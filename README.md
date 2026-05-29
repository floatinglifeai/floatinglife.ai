# floatinglife.ai

The umbrella site for **Floating Life** — a one-person studio. Deployed at https://floatinglife.ai.

This repository contains:

- `website/` — the site itself (vanilla HTML + CSS, no build step)
- `website/zh/` — Chinese version
- `.github/workflows/deploy-website.yml` — automatic deployment to Cloudflare Pages on push to `main`

## Local preview

```bash
cd website
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deployment

Pushed to Cloudflare Pages automatically on push to `main`, via GitHub Actions. Requires repository secrets:

- `CLOUDFLARE_ACCOUNT_API_TOKEN` — Cloudflare API token with Pages: Edit permission
- `CLOUDFLARE_ACCOUNT_ID` — Cloudflare account ID

## Studio

→ [github.com/floatinglifeai](https://github.com/floatinglifeai)
→ [hi@floatinglife.ai](mailto:hi@floatinglife.ai)

## License

MIT. Copyright © 2026 The Floating Life Authors.
