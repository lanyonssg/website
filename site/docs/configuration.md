---
title: Configuration
description: The settings in a Lanyon site's _config.yml, and what each special folder is for.
layout: docs
uri: /docs/configuration/
---
## _config.yml

Everything is optional.

| Setting | What it does |
| --- | --- |
| `theme` | The git URL of the site's [theme]({{ "/docs/themes/" | relative_url }}) |
| `plugins` | A list of git URLs of [plugins]({{ "/docs/plugins/" | relative_url }}) |
| `collections` | The site's [collections]({{ "/docs/collections/" | relative_url }}), such as posts |
| `url` | The site's address, such as `https://example.com`. Used by `absolute_url` |
| `baseurl` | The subfolder the site is in, such as `/blog`. Used by `relative_url` and `absolute_url` |

Any other setting is yours to use. With `name: My site`, {% raw %}`{{ site.name }}`{% endraw %} is `My site` in every template. Themes and plugins have settings of their own, listed in their READMEs.

These names are taken, because Lanyon fills them in: `pages`, `all_pages`, `data` and the names of your collections.

## Folders

| Path | What it's for |
| --- | --- |
| `_layouts/` | The HTML around pages |
| `_includes/` | Pieces of template to reuse |
| `_data/` | [YAML data]({{ "/docs/data/" | relative_url }}) |
| `_plugins/` | The site's own [plugins]({{ "/docs/writing-plugins/" | relative_url }}) |
| `_posts/`, `_recipes/`, ... | The pages of a collection, if `_config.yml` defines it |

Anything else that starts with `_` or `.` is ignored, so a folder like `_drafts/` stays private. All other files are part of the site.
