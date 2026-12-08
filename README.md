# website

[![Caveman](https://img.shields.io/badge/written_with-caveman-orange?style=flat-square)](https://github.com/JuliusBrussee/caveman)

Static profile site served by nginx in Docker. Dark mode, Fira Code, purple accents.

## Run

```sh
docker compose up -d
```

Then open http://localhost:8088. This pulls the published image `ghcr.io/katalysatorn-ai/website:latest`.
To try local changes, build it yourself: `docker build -t website:dev . && docker run --rm -p 8088:80 website:dev`.

## Image

Every push to `main` builds a multi-arch image (amd64, arm64), smoke-tests it and publishes it to
`ghcr.io/katalysatorn-ai/website` (`latest`, `sha-<short>`, and `X.Y.Z` / `X.Y` for release tags `vX.Y.Z`).
Pull requests are built and smoke-tested but not published.

## Edit

- `site/index.html` — content (look for `TODO` comments)
- `site/assets/style.css` — theme; colours are CSS variables at the top
- `nginx.conf` — server config

After editing, rebuild with `docker compose up -d --build`.
