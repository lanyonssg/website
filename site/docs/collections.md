---
title: Posts and collections
description: Add a blog or any other collection of pages to a Lanyon site, and choose its URLs.
layout: docs
uri: /docs/collections/
---
A collection is a group of pages that you can list together, such as the posts of a blog. You define each one in `_config.yml`. None are built in, not even posts.

## Add a blog

Define `posts` in `_config.yml`, with a pattern for the posts' addresses:

{% raw %}
```yaml
collections:
  posts:
    uri: /posts/{{ post.category }}/{{ post.title | snake_case }}/
```
{% endraw %}

Then write a post, as `_posts/2026-12-29-hello.md`:

```markdown
---
title: Hello World
category: news
---
My first post.
```

It is written to `/posts/news/hello_world/`. Without the `posts` entry in `_config.yml`, the `_posts` folder would be left out of the site. The date comes from the filename, or from `date` in front matter.

## List the posts

`site.posts` has the newest post first:

{% raw %}
```liquid
{% for post in site.posts %}
  <a href="{{ post.uri }}">{{ post.title }}</a> {{ post.date | date: "%d %b %Y" }}
{% endfor %}
```
{% endraw %}

## Choose the addresses

Without a `uri`, the post above is written to `/posts/hello.html`. The `uri` pattern is a Liquid template. It can use anything in the post's front matter, `site`, `data`, and any [function]({{ "/docs/functions/" | relative_url }}).

- If a key is empty, its folder is left out. Without a category, the post above is `/posts/hello_world/`.
- A pattern that ends in `/` is written as `index.html` in that folder, which works on every web server. Without the `/`, it is written as a `.html` file.
- `uri` in a post's own front matter wins over the pattern.
- Put the pattern in quotes if it starts with {% raw %}`{{`{% endraw %} or has a colon and a space in it. Otherwise YAML misreads it.

## Set defaults

Any other key in a collection is a default for its pages' front matter. This gives every post a layout:

```yaml
collections:
  posts:
    layout: post
```

A page's own front matter wins, even if it is empty: `layout:` in a post turns the default off.

## Use another folder

`directory` can be any folder in your site, at any depth. You can use it to publish notes that you write in another tool, such as Obsidian:

```yaml
collections:
  documentation:
    directory: Notes/Documentation
    layout: docs
```

Files and folders in it that start with `_` or `.`, such as `.obsidian`, are skipped. Every other text file becomes a page of the collection, and images are copied to `/documentation/`.

## Subfolders

You can sort posts into subfolders for your own use. They don't change the address or the category: `_posts/tech/hello.md` is the same post as `_posts/hello.md`.

## Your own collections

Any name works. This makes `site.recipes` from the files in `_recipes/`:

{% raw %}
```yaml
collections:
  recipes:
    uri: /recipes/{{ page.title | kebab_case }}/
```
{% endraw %}

The pattern calls the page `page`. For `posts`, you can use either `page` or `post`.

If your collections don't need any settings, a list of names is enough: `collections: [posts, recipes]`.

## List every collection

`site.collections` has all of them, in the order you define them. Each has a `name`, a `directory` and its `pages`:

{% raw %}
```liquid
{% for collection in site.collections %}
  <h2>{{ collection.name }}</h2>
  {% for page in collection.pages %}
    <a href="{{ page.uri }}">{{ page.title }}</a>
  {% endfor %}
{% endfor %}
```
{% endraw %}
