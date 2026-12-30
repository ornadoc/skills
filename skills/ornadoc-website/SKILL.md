---
name: ornadoc-website
description: Build and maintain static websites, documentation sites and blogs with Ornadoc - a folder of .orna or .md pages with a shared menu, search, clean addresses, SEO settings and a sitemap. Use when the user wants a website or docs site made with Ornadoc, or asks to add or change pages, navigation or site settings in a folder that orna builds.
license: MIT
---
# Build websites with Ornadoc

`orna build <folder>` turns every `.orna` and `.md` file into a page. For the block syntax inside a page, use the `ornadoc` skill or https://ornadoc.com/docs/blocks/.

1. In an existing site, read `.ornarc`, `_nav.orna` and one page first, and look for a build script. Match what is there.
2. Edit the source files, never the output folder.
3. Run `orna check site`. Fix every error and every `warn` line: a warning, such as a link to a page that does not exist, does not stop the build unless `.ornarc` sets `broken-links: error` or `broken-anchors: error` under `lint:`. Links to addresses (`/setup.html`) are not checked.
4. Run `orna build site -o dist`. If any page has an error, nothing is written.

`orna preview site` serves a live preview and keeps running, so start it in the background or leave it to the user.

## A small site

```
site/
  .ornarc            settings for every page
  _nav.orna          starts with "_": included, not published
  index.orna         /
  404.orna           the "not found" page
  docs/index.orna    /docs/
  docs/setup.orna    /docs/setup/
```

`.ornarc` - like front matter, without the `---` lines. Comments start with `#` and a space:

```yaml
theme:
  name: auto
  max-width: none
  accent: "#4338ca"
website:
  name: Acme
  description: Guides for Acme.
  lang: en
  url: https://example.com
  clean-urls: true
```

`_nav.orna`:

```
::: nav sticky
- **[Acme](/)**
- [Docs](/docs/index.orna)
::: theme-toggle
:::
```

`docs/setup.orna`:

```
---
title: Setup - Acme
seo:
  description: Install Acme and run it for the first time.
---
::: include file:/_nav.orna

::: container
# Setup

Back to the [docs](/docs/index.orna).
:::
```

`404.orna` is a page like any other, with `permalink: /404.html` in its front matter. Add `robots: noindex` under `seo:` to keep it out of search engines and the sitemap.

## Rules

- **Link to source files:** `[Setup](/docs/setup.orna)`, not `/docs/setup/` or `setup.html`. The build writes the final address.
- **`/` is the site folder**, for links, includes and images. To check or build one page on its own, say where that is: `orna check -root site site/docs/setup.orna`.
- **Width:** with `max-width: none`, `::: section` bands reach edge to edge, and the text goes in `::: container`.
- **Lists of pages:** `::: pages 3 sort:desc per-page:9` on a folder's `index.orna` makes a card for each page in that folder. For a blog, start file names with the date. Each card uses the page's `title` and its `card:` group (`image`, `icon`, `description`).
- **Search:** `::: search placeholder:"Search the docs..."` on any page. It needs no server.
- **Drafts:** `draft: true` keeps a page out of the build. Links to it are broken until it is published, so remove them or publish the page.
- **Addresses:** `permalink: /hello/` moves a page. Two pages with one address stop the build. `clean-urls: true` needs a web server: folder links do not open from disk.
- **SEO:** give each page a `title` and a `seo: description`. Hide pages from search engines with `robots: noindex` under `seo:`, or a list under `website:` such as `noindex: drafts/, thank-you.orna`.
- **Styling:** use theme settings and properties first. For the rest, put a `custom.css` in the site folder: `.orna-card` is every card, `#page-docs-setup` one page, `[data-theme=dark]` dark mode.
- **Browser caches:** the build adds `?v=` and a hash of the content to the addresses of images, fonts, CSS and JS files, so visitors get a changed file without a hard reload. Do not add your own `?v=`. It is on by default; to change it, set `asset-hash` under `build:` in the top folder's `.ornarc`: `false` for none, or a list of what gets one, such as `asset-hash: images, fonts` (`images`, `fonts`, `css`, `js`).
- **Other files** are copied as they are, so keep private files out of the site folder. Every `.md` file becomes a public page, a `README.md` too, and "_" hides only `.orna` and `.md` files. Hidden files and symlinks are not published.

## Plugins for websites

- `sitemap.xml`: `orna plugin add https://github.com/ornadoc/plugin-sitemap`, with the site's address as `url` under `website:`.
- Google Analytics, with a cookie banner: https://ornadoc.com/plugins/google-analytics/
- A feed of dated posts: https://ornadoc.com/plugins/feed/
- Old addresses that forward to new ones, from a `_redirects` file: https://ornadoc.com/plugins/redirects/
- A Copy button on code blocks: https://ornadoc.com/plugins/code-copy/
- Reader comments, stored in GitHub Discussions: https://ornadoc.com/plugins/comments/

A plugin can run programs on the computer. Ask the user before you install one.

Full reference: https://ornadoc.com/docs/sites/ and https://ornadoc.com/docs/page-settings/
