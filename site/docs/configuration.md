---
title: Configuration
description: The settings in a Lanyon site's _config.yml, and what each special folder is for.
layout: docs
---
## _config.yml

Everything is optional.

| Setting | What it does |
| --- | --- |
| `theme` | The git URL of the site's [theme](themes.md) |
| `plugins` | A list of git URLs of [plugins](plugins.md) |
| `collections` | The site's [collections](collections.md), such as posts |
| `exclude` | [Files to leave out](#exclude-files) of the site |
| `prettify_extensions` | [The file types](#pretty-links) that get an address without an extension |
| `url` | The site's address, such as `https://example.com`. Used by `absolute_url` |
| `baseurl` | The subfolder the site is in, such as `/blog`. Used by `relative_url` and `absolute_url` |

Any other setting is yours to use. With `name: My site`, {% raw %}`{{ site.name }}`{% endraw %} is `My site` in every template. Themes and plugins have settings of their own, listed in their READMEs.

These names are taken, because Lanyon fills them in: `pages`, `all_pages`, `data` and the names of your collections.

## Folders

| Path | What it's for |
| --- | --- |
| `_layouts/` | The HTML around pages |
| `_includes/` | Pieces of template to reuse |
| `_data/` | [YAML data](data.md) |
| `_plugins/` | The site's own [plugins](writing-plugins.md) |

Anything else that starts with `_` or `.` is ignored, so a folder like `_drafts/` stays private. All other files are part of the site. A [collection](collections.md) is a normal folder, such as `posts/`.

## Pretty links

Pages of the file types in `prettify_extensions` get [an address without an extension](pages.md#pretty-links). This is the default:

```yaml
prettify_extensions: [html, htm, md, markdown]
```

With an empty list, `[]`, `about.md` is written to `about.html` instead. A page or collection that sets `uri` isn't affected.

If there is already a file with the name that a page's folder would have, such as a script called `install` next to `install.md`, the page keeps its extension. The build warns you about it.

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
