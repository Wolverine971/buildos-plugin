<!-- plugins/buildos/README.md -->

# BuildOS plugin

Connects Claude Code and Codex to your BuildOS projects, and teaches the agent how to find, save and
update work there.

| App         | What it uses                                                              |
| ----------- | ------------------------------------------------------------------------- |
| Claude Code | The BuildOS connector at `https://build-os.com/mcp/buildos`, with sign-in |
| Codex       | The BuildOS app for ChatGPT and Codex, for looking things up              |
| Both        | The `buildos-context` skill in `skills/`                                  |

## Install in Claude Code

```bash
claude plugin marketplace add https://github.com/Wolverine971/buildos-plugin.git
claude plugin install buildos@buildos
```

Start Claude Code (or run `/reload-plugins` in an open session). In `/mcp`, select
`plugin:buildos:buildos` and sign in with the BuildOS account that joined the project. If you added
BuildOS by hand before, check which entry is active with `claude mcp list`.
[Claude Code guide](https://build-os.com/integrations/claude-code)

## Install in Codex

```bash
codex plugin marketplace add Wolverine971/buildos-plugin
codex plugin add buildos@buildos
```

The linked app offers search and fetch. For edits, add a direct connection in your local terminal:

```bash
codex mcp add buildos-actions --url https://build-os.com/mcp/buildos
```

Approve **Read and write**, select the project and open a new Codex session.
[Codex guide](https://build-os.com/integrations/codex#intent=write)

## Check a shared project

Open the project in BuildOS and choose **Share → Connect my agent**. Copy its access check into the
terminal where you will work. To confirm you can add a task, the same BuildOS server must return
`ready` and `can_write: true` for that project and offer `create_onto_task`. The check leaves the
project untouched. For a document, look for `create_onto_document` instead.
