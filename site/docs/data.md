---
title: Data files
description: Keep lists and other data in YAML files, and use them in any Lanyon template.
layout: docs
uri: /docs/data/
---
Some content isn't a page, such as the links in a menu. Put it in a YAML file in `_data/`, and use it anywhere as `data.<filename>`.

With this in `_data/menu.yaml`:

```yaml
- title: Home
  url: /
- title: About
  url: /about.html
```

any page, layout or include can loop over it:

{% raw %}
```liquid
{% for link in data.menu %}
  <a href="{{ link.url }}">{{ link.title }}</a>
{% endfor %}
```
{% endraw %}

- Files end in `.yaml` or `.yml`.
- Folders nest: `_data/team/members.yaml` is `data.team.members`.
- `site.data` is the same data, for templates that come from Jekyll.
- A file with invalid YAML stops the build.

The docs menu on this website is [a data file](https://github.com/lanyonssg/website/blob/main/site/_data/navigation.yaml).
