---
title: Command line
description: The options of the lanyon command, for one-off builds, watching for changes and serving a site.
layout: docs
---
```bash
lanyon -i site -o build
```

This builds the `site` folder into `build`.

| Option | What it does |
| --- | --- |
| `-i`, `--input` | The folder with your site. Required |
| `-o`, `--output` | The folder to build into. Required |
| `-I`, `--incremental` | Only rebuild files that changed since the last build |
| `-w`, `--watch` | Keep running, and rebuild when a file changes |
| `-s`, `--serve` | Serve the site at `http://127.0.0.1:8000/` |
| `--host`, `--port` | Serve it somewhere else |
| `--cache-file` | Where `-I` and `-w` keep track of what changed |

Use `-w -s` together while you work on a site. If `_config.yml` sets a `baseurl`, the site is served in that subfolder.

## In Docker

The `ghcr.io/lanyonssg/lanyon` image builds `/site/src` into `/site/build`, so you only need to mount those folders. Options go after the image's name:

```bash
docker run --rm -p 8000:8000 -v "$PWD/site:/site/src:ro" ghcr.io/lanyonssg/lanyon -w -s
```

## Incremental builds

With `-I` or `-w`, changing the text of a page rebuilds only that page. Changing a layout, include, plugin, data file, `_config.yml` or any page's front matter rebuilds everything. So does adding or removing a file, or a new version of Lanyon.

If a page prints another page's `content`, it can be out of date until the next full build.
