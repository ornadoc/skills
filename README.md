<p><a href="https://ornadoc.com"><img src="https://ornadoc.com/logo.svg" alt="Ornadoc" height="40"></a></p>

# Ornadoc skills

[Agent Skills](https://agentskills.io) that teach AI coding agents, such as Claude Code, to write documents, build websites and make plugins with [Ornadoc](https://ornadoc.com).

Ornadoc is Markdown plus blocks for cards, charts, grids and slides. Ask your agent for "the Q3 sales review from `data/sales.csv`, as a PDF", and with these skills it can write a file like this:

```
---
title: Q3 sales review
theme:
  name: light
  accent: "#4f46e5"
---
# Q3 sales review

::: grid 2
::: card title:"Revenue"
**$1.06M** in the quarter
:::
::: card title:"Best month"
**September**, $402k
:::
:::

::: chart line src:data/sales.csv title:"Revenue and costs, $k"
:::
```

The skill then has it run `orna check` and fix what that reports, before it builds the PDF.

## Skills

| Skill | What the agent can do with it |
|-------|-------------------------------|
| [`ornadoc`](skills/ornadoc/SKILL.md) | Write, check and build reports, PDFs and slide decks |
| [`ornadoc-website`](skills/ornadoc-website/SKILL.md) | Build and maintain a website, documentation site or blog |
| [`ornadoc-plugin`](skills/ornadoc-plugin/SKILL.md) | Write and test a plugin with your own blocks, themes or build steps |

Each skill is one file. Install all three, or only the ones you need.

## Installation

You need the `orna` command, see [installing Ornadoc](https://github.com/ornadoc/ornadoc#install). Check it with `orna version`. PDF export also needs Chrome, Chromium or Edge.

For Claude Code, on macOS and Linux:

```sh
git clone https://github.com/ornadoc/skills ornadoc-skills
mkdir -p ~/.claude/skills
cp -r ornadoc-skills/skills/* ~/.claude/skills/
```

To check it, start a new session and type `/ornadoc`: the three skills should be listed.

| To install for | Copy the folders from `skills/` to |
|----------------|------------------------------------|
| You, in every project | `~/.claude/skills/` (on Windows, `%USERPROFILE%\.claude\skills\`) |
| Everyone on a project | `.claude/skills/` in the project, and commit them |
| Another agent | Where that agent keeps its skills |

To update, run `git pull` in `ornadoc-skills` and copy the folders again. To uninstall, delete them.

## Usage

Ask for what you want, and the agent loads the skill it needs:

- "Write the Q3 sales review from `data/sales.csv` as an Ornadoc PDF."
- "Turn `notes.md` into a 10-slide Ornadoc deck."
- "Add a pricing page to our Ornadoc site and link it in the menu."
- "Make an Ornadoc plugin with a quote block in our brand colors."

Say "Ornadoc" in the request if the project has no `.orna` files yet. In Claude Code you can also start a skill yourself with `/ornadoc`, `/ornadoc-website` or `/ornadoc-plugin`.

`orna check` finds mistakes in the syntax, not in the facts, so read the numbers and text before you share a document.

## Documentation

- [Write with AI](https://ornadoc.com/docs/ai/) - prompts that work, and a cheat sheet for chat assistants that cannot load skills
- [Getting started](https://ornadoc.com/docs/getting-started/) with Ornadoc
- [Plugins](https://ornadoc.com/plugins/) you can install
- [llms.txt](https://ornadoc.com/llms.txt) - the reference for AI tools

## Contributing

Issues and pull requests are welcome, above all examples of what an agent got wrong. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

A skill is text that your agent follows, so read it before you install it. Please report vulnerabilities privately, see [SECURITY.md](SECURITY.md).

## License

MIT - see [LICENSE](LICENSE).
