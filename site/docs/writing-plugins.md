---
title: Writing a plugin
description: Write a Lanyon plugin in Python to add filters, file types and front matter keys, or to change finished pages.
layout: docs
---
A plugin is a Python file with one or more of the functions on this page. Put it in your site's `_plugins/` folder, and Lanyon runs it on the next build.

## Add a filter

```python
# _plugins/shout.py
def register_filters(env):
    env.filters["shout"] = shout

def shout(text):
    return str(text).upper() + "!"
```

{% raw %}`{{ "hello" | shout }}`{% endraw %} is now `HELLO!`. A filter with the name of a [built-in function](functions.md) replaces it.

## Handle a file type

Lanyon only knows about Liquid and layouts. Plugins add formats such as Markdown, by registering a function for a file extension:

```python
def register(lanyon):
    lanyon.file_type(".md", to_html, output=".html")

def to_html(content, page, site):
    return my_markdown_engine(content)
```

With `output`, the function is a converter: `about.md` is written as HTML. Each file type has one converter. It runs for files that have front matter. To convert the others too, add `needs_front_matter=False`.

Without `output`, it is an extension, which changes the text and keeps the type:

```python
def register(lanyon):
    lanyon.file_type(".md", add_links)
```

A type can have any number of extensions. A Markdown file goes through these steps:

1. Liquid
2. Extensions for `.md`
3. The converter for `.md`
4. Extensions for `.html`
5. Its layout

## Change which files get pretty links

`lanyon.prettify_extensions` has the file types whose pages get [an address without an extension](pages.md#pretty-links). A plugin can change it:

```python
def register(lanyon):
    lanyon.prettify_extensions.add(".rst")
```

This does nothing if the site has turned those addresses off.

## Handle a front matter key

This is a complete plugin that adds Jekyll's `permalink`:

```python
def register(lanyon):
    lanyon.front_matter("permalink", set_url)

def set_url(value, page, site):
    page["url"] = "/" + str(value).lstrip("/")
```

The function runs for every page that has the key, before any page is rendered.

## All the hooks

Every function is optional. `before_render` and `after_render` don't run for files that are copied as they are.

| Function | When it runs | What it can return |
| --- | --- | --- |
| `register(lanyon)` | Once, before pages are read | |
| `register_filters(env)` | Once, before pages are read | |
| `before_build(site)` | Once, after the config and all pages are read | A new `site` |
| `before_render(site, page, body, path)` | For each file, before its template runs | A new `(page, body)` |
| `after_render(site, page, rendered, path)` | For each file, after its layout is applied | The new text |
| `after_build(site, out_root)` | Once, after every file is written | |

Return `None` to change nothing. `after_build` is the place to write extra files, such as a sitemap, into `out_root`.

If a plugin raises an error, Lanyon prints a warning and carries on without it.

## Use other libraries

A plugin can import `python-liquid`, `PyYAML` and Python's standard library, except `tkinter`, `turtle`, `idlelib` and `ensurepip`. On some Linux systems, the binary also can't import the modules for controlling a terminal, such as `curses` and `readline`.

For any other library, put a copy of the library in a subfolder and import it relatively, as in `from .vendor import engine`. This works for pure Python libraries that use relative imports themselves.

## Share your plugin

Put the file at the top level of a git repository. Anyone can then add it by its URL. Lanyon loads every `.py` file at the top level, except `setup.py` and `conftest.py`.

If it needs other plugins, list them in a `_config.yml` in the repository, just as a site does:

```yaml
plugins:
  - https://github.com/lanyonssg/heading-ids.git
```
