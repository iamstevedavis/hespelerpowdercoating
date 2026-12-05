# Hespeler Powder Coating

[![Better Stack Badge](https://incidents.betterstack.com/status-badges/v2/monitor/2zje1.svg)](https://incidents.betterstack.com/?utm_source=status_badge)

Website for [Hespeler Powder Coating](https://hespelerpowdercoating.ca), a powder coating and sand blasting shop in Cambridge, Ontario. The badge above shows the site's uptime monitor on Better Stack.

It is a plain static site: hand-written HTML, CSS compiled from LESS, and two small scripts. There is no framework or build step beyond compiling the LESS.

## Pages

| Page | File |
| --- | --- |
| Home | `static/index.html` |
| About | `static/about.html` |
| Projects (photo gallery of finished work) | `static/projects.html` |
| Reviews | `static/reviews.html` |
| Contact (with Google Maps link) | `static/contact.html` |

## Layout

```
static/            Everything that gets published
  *.html           One file per page
  less/            LESS sources; edit these
  css/             Compiled CSS; generated from less/, but committed
  images/          Site and gallery images
  fonts/           Self-hosted Roboto
  nav.js           Mobile navigation toggle
  dark.js          Dark mode toggle
  favicon*, site.webmanifest, browserconfig.xml   Icons and app metadata
Dockerfile, docker-compose.yml    Local preview server (nginx)
less-watch-compiler.config.json   LESS watcher settings (npm)
koala-config.json                 LESS settings for the Koala app, if you prefer it
```

Styles are split per page (`about.less`, `projects.less`, ...) with shared styles in `root.less`, `critical.less`, `local.less` and `dark.less`. Mobile navigation styles live in `mobile-nav-options.less`. Sizes are written in `em` (pixel value divided by 20, e.g. `100/20em`), so LESS must be compiled with `math=always`; the watcher config already sets this.

## Working on the site

Requires Node.js and Docker.

```sh
npm install
npm run less-watch     # recompiles static/less/*.less into static/css/ on save
docker compose up      # serves static/ at http://localhost:8001
```

The container mounts `static/` directly, so HTML and compiled CSS changes show up on refresh without rebuilding.

Commit the compiled files in `static/css/` along with your LESS changes. The live site serves `static/` as-is and does not compile LESS.

## Hosting

The live site at hespelerpowdercoating.ca is hosted on Netlify, with the `static/` folder as the published directory, behind Cloudflare.

## License

See `static/LICENSE` (CC0 1.0).
