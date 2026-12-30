# website
Lanyons website because holy shit we will need documentation!

It is built with [Lanyon](https://github.com/lanyonssg/lanyon) and published to
GitHub Pages at <https://lanyonssg.github.io/website/>.

## Working on it

```
docker compose up
```

serves the site at `http://localhost:8000/website/` and rebuilds it when you
save a file.

| Path | What it is |
| --- | --- |
| `site/index.html` | The home page |
| `site/docs/` | The documentation, in Markdown |
| `site/_data/navigation.yaml` | The docs sidebar. Add new pages here |
| `site/_data/plugins.yaml` | The plugins listed on the site |
| `site/_layouts/`, `site/_includes/`, `site/assets/` | What the site adds to, or replaces in, [bland-theme](https://github.com/lanyonssg/bland-theme) |

The site is in a subfolder of its domain. Link between docs pages with the file's
name, as in `[Themes](themes.md)`. In layouts, includes and the home page, use
`{{ "/docs/themes/" | relative_url }}`.

## Publishing

`.github/workflows/pages.yml` builds every pull request, and publishes `main`.
It needs **Source** set to **GitHub Actions** in the repository's
[Pages settings](https://github.com/lanyonssg/website/settings/pages).

- **Lanyon version:** it is pinned in `.github/workflows/pages.yml` and
  `docker-compose.yml`. The docs describe that version, so update them together,
  with `lanyon_version` in `site/_config.yml`.
- **Custom domain:** set `url` to the domain and `baseurl` to `""` in
  `site/_config.yml`.
