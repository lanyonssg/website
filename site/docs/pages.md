---
title: Pages and layouts
description: How Lanyon turns files into pages, with front matter, Liquid templates, layouts and includes.
layout: docs
---
Every file in your site's folder becomes part of the site. Front matter decides [what Lanyon does with it](#what-is-rendered).

Files and folders that start with `_` or `.` are left out of the output. To leave out others, [list them in `_config.yml`](configuration.md#exclude-files).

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
| `uri` | `/docs/about/`, the page's address |
| `url` | The same as `uri`; the name Jekyll uses |
| `path` | `docs/about.html` |
| `name` | `about.html` |
| `dir` | `/docs/about/`, the folder in `uri` |
| `collection` | `pages` |
| `content` | The source after the front matter, before rendering |

Your front matter, and the defaults of a [collection](collections.md), replace any of them except `content`. For example, `uri: /about/` writes the page to `about/index.html`, whatever the file is called.

## What is rendered

Lanyon only renders files that start with front matter. It copies all other files exactly as they are, so a script or a finished HTML file can't be changed by accident.

| File | Liquid | Layout |
| --- | --- | --- |
| HTML with front matter | Yes | The one it sets |
| Markdown with front matter | Yes | The one it sets, or `default` |
| CSS or JavaScript with front matter | Yes | Only one that the file itself sets |
| Any file without front matter | No | None |
| Images and other binary files | No | None |

- **To render a file,** start it with front matter. It can be empty, so two lines of `---` are enough.
- **To copy a file as it is,** leave the front matter out. That goes for Markdown too: without front matter, `notes.md` stays `notes.md`.

For example, this stylesheet can use Liquid:

{% raw %}
```css
---
---
a { color: {{ site.link_color }}; }
```
{% endraw %}

<p class="note"><strong>No layout:</strong> set <code>layout: null</code> in a file's front matter to render it without any layout. It turns off the <code>default</code> layout of a Markdown page, and a layout that comes from a collection.</p>

## Pretty links

HTML and Markdown pages get an address without an extension. Each is written as `index.html` in a folder with its name, which works on every web server. Other files keep their path.

| Source | Address |
| --- | --- |
| `index.md` | `/` |
| `docs/setup.md` | `/docs/setup/` |
| `docs/index.md` | `/docs/` |
| `tool.php` | `/tool.php` |
| `docs/diagram.svg` | `/docs/diagram.svg` |

- To change one page's address, set `uri` in its front matter. For an error page, use `uri: 404.html`.
- To choose which file types this applies to, or turn it off, set [`prettify_extensions`](configuration.md#pretty-links).
- An HTML file without front matter keeps its path, because it isn't a page. Use that for a file that has to have an exact name, such as one that verifies your site with a search engine.

## Links between pages

Write relative links as if the page is where its source file is. In `docs/preview.md`:

```markdown
[Setup](setup.md)
![Diagram](diagram.svg)
```

Lanyon changes them in the finished page to fit its address, here to `../setup/` and `../diagram.svg`. They work for a site in a subfolder too. Links that start with `/` stay as you write them.

## Markdown

Lanyon has no Markdown converter built in. Add [markdown-mistune](https://github.com/lanyonssg/markdown-mistune) to `plugins`, and `about.md` is written as HTML. Liquid runs before the Markdown is converted, so you can use both in one file.

Like any other file, Markdown needs front matter to be rendered. If you have notes from another program that don't have any, this setting in `_config.yml` makes them pages too:

```yaml
markdown-mistune:
  require_front_matter: false
```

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
- A Markdown page that doesn't set one uses `default`, if there is one. Set `layout: null` for no layout.
- A stylesheet or script only gets a layout that it sets itself, such as `layout: something.css`.

## Includes

Files in `_includes/` are pieces to reuse in any page or layout, as `header.html` is above.

## List your pages

`site.pages` has every page that isn't in a [collection](collections.md), sorted by filename. `site.all_pages` has those too.

{% raw %}
```liquid
{% for p in site.pages %}
  <a href="{{ p.uri }}">{{ p.title }}</a>
{% endfor %}
```
{% endraw %}
