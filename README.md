# Dewpoint Skin Rituals

Built and maintained by [gtkrshnaaa](https://github.com/gtkrshnaaa).

Design stock clean skincare catalog scaffold with product detail, routine builder, favorites, and cart drawer.

This repository is currently a scaffold template. The full product requirements live in [docs/prd.md](docs/prd.md).

## Design Direction

Pure crisp monochrome light: canvas `#fafafa`, accent `#111111`, primary button `#111111`. Typography pairs `'DM Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif` for display headings with `'DM Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif` for interface copy.

## Routes

| `index.html` | Home |
| `pages/products.html` | Products |
| `pages/routines.html` | Routines |
| `pages/journal.html` | Journal |
| `pages/about.html` | About |

## Local Preview

Open `index.html` directly in a browser. No build step or install is required.

To serve over HTTP instead:

```bash
python3 -m http.server 4318 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:4318`.

## Container Deployment

```bash
./scripts/sh/deploy.sh
```

The site is published on `http://127.0.0.1:4318` by default. Override the port with `HOST_PORT=4418 ./scripts/sh/deploy.sh`.

Other lifecycle commands:

```bash
./scripts/sh/redeploy.sh   # fast-forward the current branch, then redeploy
./scripts/sh/teardown.sh   # remove the container and network
```

## Architecture

```text
w0009-skincare-ritual-catalog/
├── index.html
├── pages/                   route placeholders
├── assets/favicon.svg
├── src/
│   ├── data/site.data.js
│   ├── components/header.js, footer.js
│   ├── styles/tokens.css, base.css, components.css
│   └── main.js
├── scripts/sh/              deploy, redeploy, teardown, host-budget
├── docker/                  Dockerfile, docker-compose.yml, nginx.conf
├── docs/prd.md
├── tasks/
├── package.json
├── LICENSE
└── README.md
```

## Status

Scaffold template only: shared shell, theme tokens, placeholder routes, and deployment orchestration are present. Catalog data, page content, interactions, and automated tests will be added incrementally.
