---
title: Functions
description: The functions built into Lanyon for use in templates, for text, links, dates and lists.
layout: docs
uri: /docs/functions/
---
Pass a value into a function with `|`, and any arguments after a colon:

{% raw %}
```liquid
{{ post.title | snake_case }}
{{ page.date | date_to_string: "ordinal", "US" }}
```
{% endraw %}

These come with Lanyon, along with all of [Liquid's own](https://shopify.github.io/liquid/), such as `upcase`, `replace` and `sort`. [Plugins]({{ "/docs/writing-plugins/" | relative_url }}) can add more.

## Text case

The examples start from `Phrases LikE This`. Words are split on spaces and punctuation, not on capitals.

| Function | Result |
| --- | --- |
| `snake_case` | `{{ "Phrases LikE This" | snake_case }}` |
| `kebab_case` | `{{ "Phrases LikE This" | kebab_case }}` |
| `camel_case` | `{{ "Phrases LikE This" | camel_case }}` |
| `pascal_case` | `{{ "Phrases LikE This" | pascal_case }}` |
| `title_case` | `{{ "Phrases LikE This" | title_case }}` |
| `slugify` | `{{ "Phrases LikE This" | slugify }}`. Takes Jekyll's modes, such as `"pretty"` |

## Links

With `url: https://example.com` and `baseurl: /blog` in `_config.yml`:

| Function | `/about.html` becomes |
| --- | --- |
| `relative_url` | `/blog/about.html` |
| `absolute_url` | `https://example.com/blog/about.html` |

## Dates

| Function | Result |
| --- | --- |
| `date_to_string` | `{{ "2026-12-29" | date_to_string }}` |
| `date_to_string: "ordinal", "US"` | `{{ "2026-12-29" | date_to_string: "ordinal", "US" }}` |
| `date_to_long_string` | `{{ "2026-12-29" | date_to_long_string }}` |
| `date_to_xmlschema` | `{{ "2026-12-29" | date_to_xmlschema }}` |
| `date_to_rfc822` | `{{ "2026-12-29" | date_to_rfc822 }}` |

## Lists

| Function | Result |
| --- | --- |
| `group_by: "category"` | A list of groups, each with `name`, `items` and `size` |
| `where: "tags", "python"` | The items where the key is that value, or a list that contains it |
| `where_exp: "p", "p.year > 2025"` | The items for which the condition is true |
| `push: x`, `unshift: x` | The list with `x` added at the end or the start |
| `pop`, `shift` | The list without its last or first item |
| `array_to_sentence_string` | `a, b, and c` |

## Text and data

| Function | Result |
| --- | --- |
| `number_of_words` | How many words there are |
| `normalize_whitespace` | Each run of spaces and line breaks as one space |
| `xml_escape` | The text with `&`, `<`, `>` and `"` escaped |
| `jsonify` | The value as JSON |
