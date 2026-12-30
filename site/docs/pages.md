---
title: Pages and layouts
description: How Lanyon turns files into pages, with front matter, Liquid templates, layouts and includes.
layout: docs
uri: /docs/pages/
---
Every file in your site's folder is written to the same path in the output. Text files go through [Liquid](https://shopify.github.io/liquid/) first, whatever their type. Images and other binary files are copied as they are.

Files and folders that start with `_` or `.` are left out of the output. To leave out others, [list them in `_config.yml`]({{ "/docs/configuration/#exclude-files" | relative_url }}).

## Front matter

A file can start with a block of YAML. Its keys are available as `page`:

{% raw %}
```html
---
title: About us
layout: default
---
<h1>{{ page.title }}</h1>
```
{% endraw %}

Lanyon adds some keys of its own. For `docs/about.html` they are:

| Key | Value |
| --- | --- |
| `uri` | `/docs/about.html`, where the page is written |
| `url` | The same as `uri`; the name Jekyll uses |
| `path` | `docs/about.html` |
| `name` | `about.html` |
| `dir` | `/docs/` |
| `collection` | `pages` |
| `content` | The source after the front matter, before rendering |

Your front matter, and the defaults of a [collection]({{ "/docs/collections/" | relative_url }}), replace any of them except `content`. For example, `uri: /about/` writes the page to `about/index.html`, whatever the file is called.

## Markdown

Lanyon has no Markdown converter built in. Add [markdown-mistune](https://github.com/lanyonssg/markdown-mistune) to `plugins`, and `about.md` becomes `about.html`. Liquid runs before the Markdown is converted, so you can use both in one file.

## Layouts

A layout is the HTML around a page. Put it in `_layouts/`, with {% raw %}`{{ content }}`{% endraw %} where the page goes:

{% raw %}
```html
<!doctype html>
<html lang="en">
<title>{{ page.title }}</title>
<body>
{% include "header.html" %}
{{ content }}
</body>
</html>
```
{% endraw %}

- `layout: default` in front matter uses `_layouts/default.html`.
- A layout can have a layout of its own, set in the same way.
- A Markdown page that doesn't set one uses `default`, if there is one. Set `layout: false` for none.

## Includes

Files in `_includes/` are pieces to reuse in any page or layout, as `header.html` is above.

## List your pages

`site.pages` has every page that isn't in a [collection]({{ "/docs/collections/" | relative_url }}), sorted by filename. `site.all_pages` has those too.

{% raw %}
```liquid
{% for p in site.pages %}
  <a href="{{ p.uri }}">{{ p.title }}</a>
{% endfor %}
```
{% endraw %}

An HTML page needs front matter to be listed, but it can be empty.
