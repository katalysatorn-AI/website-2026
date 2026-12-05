# website

[![Caveman](https://img.shields.io/badge/written_with-caveman-orange?style=flat-square)](https://github.com/JuliusBrussee/caveman)

Static profile site served by nginx in Docker. Dark mode, Fira Code, purple accents.

## Run

```sh
docker compose up -d --build
```

Then open http://localhost:8088.

## Edit

- `site/index.html` — content (look for `TODO` comments)
- `site/assets/style.css` — theme; colours are CSS variables at the top
- `nginx.conf` — server config

After editing, rebuild with `docker compose up -d --build`.
