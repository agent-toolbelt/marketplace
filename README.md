# agent-toolbelt marketplace

A Claude Code plugin marketplace. Each entry pins one plugin to a tagged release, so an install changes only when an
entry here moves to a new tag.

| Plugin | Source | What it does |
|---|---|---|
| conventions | [agent-toolkit](https://github.com/agent-toolbelt/agent-toolkit) `plugins/conventions` | Working conventions as an instruction file, an output style and writing skills |
| humanizer | [blader/humanizer](https://github.com/blader/humanizer) | Removes AI writing patterns from prose, required by the conventions writing skills |
| integrations | [agent-toolkit](https://github.com/agent-toolbelt/agent-toolkit) `plugins/integrations` | Plannotator reviews of a branch or a worktree in the browser |
| layout-mod | [layout-mod](https://github.com/agent-toolbelt/layout-mod) | Orders the rows above the prompt and the cells beside it |
| pipeline | [agent-toolkit](https://github.com/agent-toolbelt/agent-toolkit) `plugins/pipeline` | Runs planned work as lanes, from the spec to the close |
| statusline-mod | [statusline-mod](https://github.com/agent-toolbelt/statusline-mod) | A status line above the prompt and one row per running agent |

## Install

```sh
claude plugin marketplace add agent-toolbelt/marketplace
claude plugin install conventions@agent-toolbelt
```

Auto-update is off for a marketplace added this way, so `claude plugin update <plugin>@agent-toolbelt` fetches a
release once its entry here has moved.

## Releases

A plugin release bumps `version` in the plugin's `.claude-plugin/plugin.json`, and `claude plugin tag --push` in the
plugin's folder creates and pushes the tag `<plugin>--v<version>`. The release reaches this marketplace with a commit
that sets the entry's `ref` to that tag and its `sha` to the tagged commit.
