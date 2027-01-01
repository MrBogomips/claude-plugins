# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## What this repository is

The `mrbogomips` Claude Code marketplace. It contains no plugin code: the only functional file
is `.claude-plugin/marketplace.json`, which lists plugins hosted in their own repositories.
`README.md` is the user-facing install guide and must list the same plugins as the manifest.

Users install with `/plugin marketplace add MrBogomips/claude-plugins` and
`/plugin install <plugin>@mrbogomips`.

## Commands

```bash
# Validate the manifest (must pass before every commit)
claude plugin validate . --strict

# Install test in an isolated config that leaves the real ~/.claude untouched
export CLAUDE_CONFIG_DIR=$(mktemp -d)
claude plugin marketplace add "$PWD"          # local working copy; or MrBogomips/claude-plugins after push
claude plugin install <plugin>@mrbogomips
claude plugin list                            # expect <plugin>@mrbogomips with the version from its plugin.json
rm -rf "$CLAUDE_CONFIG_DIR"
```

## Rules for plugin entries

- **No `version` in an entry.** The version is read from the `plugin.json` in the plugin's own
  repository, so releasing a plugin never requires a change here.
- **Sources:** `{"source": "url", "url": "https://github.com/MrBogomips/<repo>.git"}` for a plugin at a
  repo root, only when the repository holds nothing but the plugin; never the `github` form: Codex reads this marketplace too and skips such an entry;
  `git-subdir` with `url` and `path` for a plugin in a subfolder (e.g. the plugins of
  `MrBogomips/claude-code`). Use `ref`/`sha` only for a temporary test against an unmerged
  branch, and remove it before committing. Standing exception: a plugin whose repository
  publishes its built tree on a release branch is listed with that `ref` (`askstage`:
  `release`). An edit that removes the `ref` of `askstage` is refused: its `main` holds no built
  plugin.
- **An install copies the whole source.** Everything git tracks under the source reaches the user, and no list
  of files can be left out. A repository that also keeps tests, a site, documentation or other plugins puts the
  plugin in `plugins/<name>/`, listed with `git-subdir`. Before listing a plugin, install it and look at its
  folder in the cache.
- **Only installable, public repos.** A GitHub source works only if the repo, as committed,
  holds everything the plugin needs at runtime, and only for users with git access to it.
- Plugin names must not start with `claude-`, `anthropic-`, `anthropics-`, `cc-plugin-`.
- Reference: https://code.claude.com/docs/en/plugins/marketplace-reference.md

## Duplicate marketplaces

One MrBogomips repo still publishes its own marketplace (`mrbogomips-tools` in `claude-code`). `kaizen` and `personal-voice` moved from `claude-code` to `MrBogomips/skills`
(its `plugins/` folder, listed here with `git-subdir`) and left `mrbogomips-tools`. When one of their plugins is added
here, a user who has both marketplaces sees it twice: propose removing the per-repo marketplace,
through a PR in that repo. `MrBogomips/skills` and `MrBogomips/harness-maker` (formerly `agentic-harness`, whose
`mrbogomips-harness` marketplace was removed in 0.12.0) and `MrBogomips/artifacts` have no marketplace of their own.

Installations cannot be moved between marketplaces (`renames` works only within one
marketplace): users must uninstall from the old marketplace and reinstall from `mrbogomips`.

Not listed yet, and why:
- `aios`: private repo. `everything-claude-code`: a fork, never listed.

## Conventions

- Conventional commits (`feat:`, `fix:`, `docs:`, `chore:` …).
- Base branch: `main`.
