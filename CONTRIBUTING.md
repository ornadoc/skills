# Contributing

Issues and pull requests are welcome. By taking part you agree to the [code of conduct](CODE_OF_CONDUCT.md). Report vulnerabilities privately, as the [security policy](SECURITY.md) says, not in an issue.

## Reporting a bug

[Open an issue](https://github.com/ornadoc/skills/issues/new) with the skill, the agent you use, what you asked for, what it wrote, and what you expected.

## Making a change

- Each skill is one file, `skills/<name>/SKILL.md`. The `name` in its front matter is the folder's name, and the `description` says when an agent should use it.
- Keep it short: an agent reads the whole file each time. Add what agents get wrong, and link to [ornadoc.com](https://ornadoc.com) for the rest.
- There is no automated test yet. Run every example you change through `orna check` with the latest `orna`, then try the skill with an agent.

## Sending a pull request

- Keep it to one change, and say what it does and why.
- Start the commit message with a type, such as `fix: correct the chart syntax` or `feat: add a skill`.
