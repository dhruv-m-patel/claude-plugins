# claude-plugins

My Claude Code plugins, kept in one place so a new machine gets the same skills and working rules with a few commands.

## Plugins

- `writing-styles` has two skills. `concise-mode` keeps chat replies short. `distilled-writing` writes rule-form guidance and pull request descriptions.
- `code-contracts` has one skill, `code-contracts`: the engineering rules I work to with Claude (repo conformance, surgical changes, commits, research, tests, verification).
- `usage-tracker` has one skill, `usage-analyzer`: a usage report covering cost and token trends, model mix, cache use, work types and prompt quality. It needs the `ccusage` and `claude-spend` CLIs and asks you to install them before it runs.

## Install

```
/plugin marketplace add dhruv-m-patel/claude-plugins
/plugin install writing-styles@dhruv-m-patel
/plugin install code-contracts@dhruv-m-patel
/plugin install usage-tracker@dhruv-m-patel
```

`code-contracts` refers to the `concise-mode` and `distilled-writing` skills from `writing-styles`, and to `humanizer:humanizer`, which is a separate plugin.

## Layout

```
.claude-plugin/marketplace.json     lists every plugin
plugins/<name>/.claude-plugin/      plugin.json and icon.png
plugins/<name>/skills/<skill>/      SKILL.md
```

## Changing a plugin

Bump `version` in that plugin's `plugin.json` in the same change. Installed copies only update when the version changes.

Check before pushing:

```
claude plugin validate . --strict
claude plugin validate plugins/<name> --strict --profile directory
```

CI runs the same checks on every push and pull request.
