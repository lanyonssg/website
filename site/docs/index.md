---
title: Getting started
description: Build your first Lanyon site with Docker or the lanyon binary.
layout: docs
---
You need [Docker](https://docs.docker.com/get-started/get-docker/) for this page, or you can [use the binary](#without-docker).

## Make a site

In an empty folder, make a `site` folder with two files in it. `site/_config.yml` picks a theme and a Markdown plugin:

```yaml
theme: https://github.com/lanyonssg/bland-theme.git
plugins:
  - https://github.com/lanyonssg/markdown-mistune.git
```

`site/index.md` is your first page. The two lines at the top are its front matter. A page needs it to be rendered, but it can be empty:

```markdown
---
---
Hello from Lanyon.
```

## See it in your browser

Next to the `site` folder, save this as `docker-compose.yml`:

```yaml
services:
  lanyon-serve:
    image: ghcr.io/lanyonssg/lanyon:latest
    command: -w -s
    ports:
      - 8000:8000
    volumes:
      - ./site:/site/src
```

Run `docker compose up` and open `http://localhost:8000/`. When you save a file, Lanyon rebuilds what changed. Refresh the page to see it.

## Build it once

To get the finished files, for example to upload them, run:

```bash
docker run --rm -v "$PWD/site:/site/src:ro" -v "$PWD/build:/site/build" ghcr.io/lanyonssg/lanyon
```

The website is now in `build`.

## Without Docker

Each [release](https://github.com/lanyonssg/lanyon/releases) has a `lanyon` binary for Linux on amd64 and arm64. It doesn't need Python. It does need `git`, to fetch themes and plugins.

```bash
curl -Lo lanyon https://github.com/lanyonssg/lanyon/releases/latest/download/lanyon-linux-amd64
chmod +x lanyon
./lanyon -i site -o build -w -s
```

## Next steps

- [Add pages and layouts](pages.md)
- [Add a blog](collections.md)
- [Publish to GitHub Pages](github-pages.md)
