---
title: Themes
description: Use a Lanyon theme from a git repository, change parts of it, or make your own.
layout: docs
---
A theme is a git repository with layouts, includes and assets. A site uses one theme, set by its URL in `_config.yml`:

```yaml
theme: https://github.com/lanyonssg/bland-theme.git
```

Give the full URL, ending in `.git`. Any git host works. [bland-theme](https://github.com/lanyonssg/bland-theme) is a small theme to use as it is, or to learn from.

## Change part of a theme

A file at the same path in your site replaces the theme's. To write your own footer for bland-theme, make `_includes/footer.html`. The rest of the theme stays as it is, and you don't need a fork.

This website uses bland-theme with its own head, header and footer, and one more stylesheet.

## Make a theme

Copy bland-theme into a new git repository and change it. Lanyon uses these parts of the repository, and ignores the rest:

| Path | What it does |
| --- | --- |
| `_layouts/`, `_includes/` | Available to the site's pages |
| `assets/` | Written to `assets/` in the site. A stylesheet needs front matter to use Liquid |
| `plugins` in `_config.yml` | Plugins that the theme needs. Sites that use the theme get them too |

So that your theme also works for a site in a subfolder, pass its links through `relative_url`:

{% raw %}
```liquid
<link rel="stylesheet" href="{{ '/assets/style.css' | relative_url }}">
```
{% endraw %}

## Updates

Lanyon uses the latest commit on the theme's default branch, and checks for a new one each time you run it. There is no way to pin a version yet.
