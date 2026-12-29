# Hosting CODECRAFT

This repository contains the complete static website at its root. It has no
build step and is deployed to GitHub Pages at
**https://codecraftth.github.io/codecraft/**.

## GitHub Pages

1. In repository **Settings → Pages**, select **GitHub Actions** as the build
   and deployment source.
2. Push to `main`, or run **Actions → Deploy CODECRAFT → Run workflow**.
3. The workflow uploads the repository's static files and publishes them to
   GitHub Pages.

The site uses relative asset paths, so it works from the `/codecraft/`
project-site subpath.

## Run locally

```bash
python3 -m http.server 8000
```

Open http://localhost:8000/.
