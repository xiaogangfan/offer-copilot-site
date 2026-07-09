# Offer Copilot Website

Static Cloudflare Pages site for Offer Copilot.

Detailed free deployment plan: `../docs/WEBSITE_FREE_DEPLOYMENT_PLAN.md`.

Live free preview: `https://xiaogangfan.github.io/offer-copilot-site/`.
Release assets: `https://github.com/xiaogangfan/offer-copilot-downloads/releases/tag/v0.0.0-beta.1`.

## Local preview

```bash
python3 -m http.server 8080 --directory site
```

Open `http://127.0.0.1:8080/`.

## Release asset

The download page links to:

```text
site/release/Offer Copilot-0.0.0-arm64.dmg
site/release/Offer Copilot-0.0.0-x64.exe
```

Before deploying, copy the verified installers into `site/release/` or replace the links with the final GitHub Release URLs.
