# Contributing

Thanks for your interest in contributing. `ai-tools` is a marketplace of Claude Code plugins and
skills, so most changes are Markdown (`SKILL.md`) and JSON (manifests), with a little Python in the
`logo-package` skill.

## Before you start

- **Bugs:** search existing issues, then open one with steps to reproduce, what you expected and what
  happened.
- **New skills, plugins and larger changes:** open an issue or a discussion first so we can agree on the
  approach before you spend time on a pull request.
- **Questions:** use the repository's Discussions tab rather than an issue.

By participating you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Layout

- `.claude-plugin/marketplace.json` lists the plugins in the marketplace.
- Each plugin lives in `claude-code/plugins/<plugin>/` with a `.claude-plugin/plugin.json` and one
  `skills/<skill>/SKILL.md` per skill.
- `README.md` has a structure diagram and a table of skills.

[CLAUDE.md](CLAUDE.md) has more detail and a list of gotchas.

## Adding a skill to an existing plugin

1. Create `claude-code/plugins/<plugin>/skills/<skill>/SKILL.md`. It must start with a `---`
   frontmatter block that has at least `name` and `description`. The `description` tells Claude when to
   use the skill, so be specific about the trigger.
2. Add `./skills/<skill>` to the `skills` list in that plugin's `.claude-plugin/plugin.json`. A skill
   that is on disk but not listed is not loaded, and CI fails on it.
3. Add a row for it to the skills table in `README.md` (and to the structure diagram).
4. Run the checks below.

## Adding a plugin

1. Create `claude-code/plugins/<plugin>/.claude-plugin/plugin.json` with `name`, `description`,
   `author` and a `skills` list, plus the skills themselves as above.
2. Add an entry to `plugins` in `.claude-plugin/marketplace.json`, with `name`, a `source` of
   `./claude-code/plugins/<plugin>` and a `description`.
3. Add a section for the plugin to `README.md`.
4. Run the checks below.

The manifests deliberately have no `version` field, so `claude plugin validate` warns about it. That
warning is expected.

## Running the checks locally

You need `jq` and [ShellCheck](https://www.shellcheck.net/). Run these from the repository root:

```bash
.github/scripts/validate-plugins.sh                         # manifests, SKILL.md frontmatter, skill lists
shellcheck .claude/hooks/*.sh .github/scripts/*.sh          # lint the shell scripts
claude plugin validate .                                    # optional: needs the Claude CLI
```

To try your change in Claude Code, run `/plugin marketplace add ./` from the repository root, then
install the plugin from it.

The `logo-package` skill has its own Python tests. They need `uv`, `potrace` and Google Chrome (see the
README):

```bash
cd claude-code/plugins/chrisbloom7-design/skills/logo-package/scripts && uv run pytest
```

## What CI checks

The `Validate` workflow runs on every pull request and on pushes to `main`:

- **Validate manifests and skills** runs `.github/scripts/validate-plugins.sh`: every `plugin.json` and
  `marketplace.json` is valid JSON, every `SKILL.md` has `name` and `description` frontmatter, and each
  plugin's `skills` list matches the skill directories on disk.
- **ShellCheck** lints the shell scripts under `.claude/hooks/` and `.github/scripts/`.
- **ci-gate** passes only when both jobs above pass. It is the required check for merging into `main`.

CI does not run the `logo-package` pytest suite or `claude plugin validate`, so run those yourself when
you touch that code.

## Sending a pull request

1. Fork the repository and create a branch from `main`.
2. Make a focused change. Keep unrelated cleanups in separate pull requests.
3. Run the checks above.
4. Write clear commit messages in the imperative mood ("Add X", not "Added X").
5. Open the pull request and mark it as a draft if it is not ready for review.

Changes to `.claude/`, `CLAUDE.md`, `.github/`, `.claude-plugin/` and `claude-code/plugins/` need the
maintainer's review, because they run or steer Claude Code on other people's machines.

## Review

I review pull requests as time allows and may ask for changes. A pull request that sits with no activity
for a while may be closed; you are welcome to reopen it.

## License of contributions

By contributing you agree that your contribution is licensed under the repository's license, the
[GNU General Public License v3.0](LICENSE).
