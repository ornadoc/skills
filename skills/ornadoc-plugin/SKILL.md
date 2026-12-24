---
name: ornadoc-plugin
description: Write, test and fix Ornadoc plugins - a plugin.yaml that adds custom blocks, code fences, inline elements, color themes or website build steps to the orna command. Use when the user wants a custom or branded Ornadoc block or theme, wants to run a program from a document or after a site build, or is editing a plugin.yaml for orna.
license: MIT
---
# Write Ornadoc plugins

A plugin is a folder with a `plugin.yaml`. First check that one is needed: colors, fonts and variables that documents share belong in an `.ornarc`, and repeated content in a file used with `::: include file:_part.orna`.

1. Write `plugin.yaml` and a small document that uses everything in it.
2. Install it into a test folder, so the user's own plugins stay as they are:

   ```bash
   export ORNA_PLUGINS=/tmp/orna-test-plugins
   orna plugin add ./acme
   orna check test.orna && orna build test.orna
   ```

   Set `ORNA_PLUGINS` again in every new shell. Without it, these commands use the user's own plugins folder.

3. After each change run `orna plugin update acme`: `add` copies the folder, so edits do not show until then. If a plugin cannot load, for example because a block name is taken, every command stops with an error until you fix it and run the update again, or run `orna plugin remove acme`.
4. Look at the built page, not only at the check.

## plugin.yaml

```yaml
name: acme              # lowercase letters, digits and -
version: 1.0.0
description: Acme brand blocks and theme

themes:                 # used as "name: acme" under theme:
  acme:
    page-bg: "#fdfbf7"  # also: muted on-accent surface surface-2 border code-bg
    text: "#1f2933"
    accent: "#be185d"

blocks:
  note:                 # ::: note title:"Heads up"
    options: [title]
    css: .note{border-left:4px solid var(--accent);padding:.2em 1em}
    template: |
      **${title}**

      ${body}
```

| Key of a block | Meaning |
|----------------|---------|
| `template` | Ornadoc source the block becomes. `${body}` is its content (for an inline, the label), `${title}` an option, `${1}` the first plain word after the name |
| `run` | A program that prints the Ornadoc source, instead of `template` |
| `options` | The block's own options. Any other option must be a CSS property |
| `css` | Added to pages that use the block, which is a `<div class="name">` |
| `js` | A list of script files in the plugin, added to pages that use the block |
| `void` | `true` for a one-line block with no closing `:::` |

`fences:` (```` ```name ````) and `inlines:` (`:name[label]`) take the same keys. In a template, an option that is not set is empty and there is no default: without a `title`, the block above shows a stray horizontal line. For optional parts, use `run`. A misspelled key in `plugin.yaml` is ignored without an error. With only `js`, a fence keeps its source in a `<pre>` for the script to read, and an inline becomes `<span class="name" data-label="label">`.

## Blocks made by a program

```yaml
name: quotes
blocks:
  quote:
    options: [author]
    run: [python3, ./quote.py]
```

```python
import json, sys

block = json.load(sys.stdin)
print("> " + block["body"].strip().replace("\n", "\n> "))
print(">")
print("> - *" + block["attrs"].get("author", "Anonymous") + "*")
```

- It starts in the plugin's folder, once per block, with JSON on standard input: `name`, `args`, `attrs`, `body`, `dir` (the document's folder) and `root` (the site's folder).
- Shell scripts can read `ORNA_DIR`, `ORNA_ROOT` and `ORNA_OPT_<NAME>` instead: `max-depth:2` is `ORNA_OPT_MAX_DEPTH=2`.
- To report an error, print it to standard error and exit with a status other than 0. It is stopped after 10 seconds.
- `body` and `attrs` come from the document, which may be written by a stranger. Never pass them to a shell or `eval`, and only read files inside `root`.

## Website steps

| Key | Runs | Output |
|-----|------|--------|
| `after-build: [bash, ./x.sh]` | Once after `orna build <folder>`. `ORNA_SITE` is the source folder, `ORNA_OUT` the built one. Stopped after 2 minutes | Shown in the terminal |
| `head: [bash, ./x.sh]` | Once per site check, build or preview. `ORNA_ROOT` is the source folder | HTML, added as it is to the `<head>` of every page |

Neither runs for a single document. Both get `ORNA_CONFIG` (the site's `.ornarc`) and the plugin's settings as `ORNA_OPT_<KEY>`, from the `.ornarc`:

```yaml
plugins:
  acme:
    api-id: "123"
```

Here the program gets `ORNA_OPT_API_ID=123`.

Escape setting values before you print them in `head`.

## Rules

- Templates and programs write Ornadoc source, not HTML: HTML is removed without an error. Only `css`, `js` and `head` go into the page as they are.
- A plugin cannot replace a built-in block, fence, inline element or theme, or one from another plugin.
- Keep scripts and fonts in the plugin folder, so pages work offline and in PDFs.
- Installing a plugin lets it run programs, and `orna check` runs them too (`run` and `head`). Read one before you install it, and ask the user before you add it to their own plugins folder.

Full reference: https://ornadoc.com/dev/plugins/. Published plugins to learn from: https://ornadoc.com/plugins/
