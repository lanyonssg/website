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
| `exclude` | [Files to leave out](#exclude-files) of the site |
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

Anything else that starts with `_` or `.` is ignored, so a folder like `_drafts/` stays private. All other files are part of the site. A [collection]({{ "/docs/collections/" | relative_url }}) is a normal folder, such as `posts/`.

## Exclude files

`exclude` lists files and folders to leave out of the site:

```yaml
exclude:
  - AGENT.md        # every AGENT.md, in any folder
  - "*.yaml"        # every .yaml file, in any folder
  - ./README.md     # only the README.md next to _config.yml
  - docs/drafts     # only that folder, and everything in it
  - "docs/**/*.txt" # every .txt file in docs and its subfolders
```

- A name on its own matches in any folder. A pattern with a `/` in it is a path from your site's folder.
- `*` matches any text in one name, `?` matches one character, and `**` matches any number of folders. Upper and lower case are different.
- End a pattern with `/` to match only folders.
- Put a pattern that starts with `*` in quotes, because YAML needs them.
- Excluded files aren't in `site.pages` or in any collection. The list also applies to a theme's `assets/`.
- Lanyon still uses `_config.yml`, `_data/`, `_layouts/`, `_includes/` and `_plugins/`, even if a pattern matches files in them.
