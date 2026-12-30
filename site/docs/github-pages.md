---
title: Publish to GitHub Pages
description: Build a Lanyon site with GitHub Actions and publish it to GitHub Pages.
layout: docs
---
GitHub's built-in Pages builder only runs Jekyll. To use Lanyon, let GitHub Actions build the site and publish the result. This website is published that way.

## Add the workflow

With your site in a `site` folder, save this as `.github/workflows/pages.yml`:

{% raw %}
```yaml
name: Pages

on:
  push:
    branches: [main]

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  publish:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v7
      - name: Build with Lanyon
        run: |
          docker run --rm \
            -v "$PWD/site:/site/src:ro" \
            -v "$PWD/build:/site/build" \
            ghcr.io/lanyonssg/lanyon:{% endraw %}{{ site.lanyon_version }}{% raw %}
      - uses: actions/upload-pages-artifact@v5
        with:
          path: build
      - id: deployment
        uses: actions/deploy-pages@v5
```
{% endraw %}

The image has a version number so that a new Lanyon release can't change your site until you choose to update.

## Turn on Pages

In your repository on GitHub, open **Settings**, then **Pages**. Under **Build and deployment**, set **Source** to **GitHub Actions**. The next push to `main` publishes the site.

## Sites in a subfolder

Unless you use a custom domain or a repository named `you.github.io`, your site is in a subfolder, such as `you.github.io/my-site/`. Tell Lanyon in `_config.yml`:

```yaml
url: https://you.github.io
baseurl: /my-site
```

Relative links, such as `[About](about.md)`, [work without any changes](pages.md#links-between-pages). Pass links that start with `/` through `relative_url`, in pages and in layouts:

{% raw %}
```liquid
[About]({{ "/about/" | relative_url }})
<link rel="stylesheet" href="{{ '/assets/style.css' | relative_url }}">
```
{% endraw %}

Lanyon doesn't change links that start with `/` by itself, so a theme or plugin has to do the same. The links in bland-theme and wikilinks don't use `baseurl` yet. They work at the top of a domain, but not in a subfolder. This website [replaces the theme's header and head](https://github.com/lanyonssg/website/tree/main/site/_includes) with its own for that reason.
