---
title: Using plugins
description: Add plugins to a Lanyon site by the URL of their git repository.
layout: docs
uri: /docs/plugins/
---
Add a plugin by listing its git repository in `_config.yml`:

```yaml
plugins:
  - https://github.com/lanyonssg/markdown-mistune.git
  - git@gitlab.example.com:team/our-plugin.git
```

Always give the full URL, ending in `.git`. Lanyon doesn't assume GitHub or any other host. Private repositories work if `git` can already open them without asking for a password.

## Available plugins

{% include "plugin-list.html" %}

## Only use plugins you trust

A plugin runs as normal Python, with the same permissions as Lanyon. Lanyon uses the latest commit of each one, and there is no way to pin a version yet. So anyone who can push to a plugin's repository can run code on the machine that builds your site. The same goes for a theme, because a theme can bring plugins.

## When a repository can't be reached

Lanyon keeps a copy of each repository in `~/.cache/lanyon/repos/`. If it can't fetch a new one, it warns you and uses the copy. If there is no copy yet, the build fails.

## Load order

Plugins load in the order you list them, followed by the `.py` files in your site's own `_plugins/` folder. If two convert the same file type, the last one wins.

A plugin can require others. Those load first, so what you list in your site wins.
