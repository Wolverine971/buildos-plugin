# BuildOS plugin

[BuildOS](https://build-os.com) keeps your projects, tasks, documents and plans in one place. This
plugin lets Claude Code and Codex work from them, so you can stop explaining the same project in
every new chat.

You need a BuildOS account. You choose which projects each app can see when you sign in.

## Claude Code

In your terminal:

```bash
claude plugin marketplace add https://github.com/Wolverine971/buildos-plugin.git
claude plugin install buildos@buildos
```

Start `claude`, type `/mcp`, pick `plugin:buildos:buildos` and choose **Authenticate**.
[Step-by-step guide](https://build-os.com/integrations/claude-code)

## Codex

```bash
codex plugin marketplace add Wolverine971/buildos-plugin
codex plugin add buildos@buildos
```

This looks things up in BuildOS. To let Codex add and edit work too, follow the
[Codex guide](https://build-os.com/integrations/codex#intent=write).

## Try it

- "Show me what needs attention across my BuildOS projects."
- "Open my launch project in BuildOS and summarize where it stands."
- "Save these notes to BuildOS."

## Update

Claude Code:

```bash
claude plugin marketplace update buildos
claude plugin update buildos@buildos
```

Codex:

```bash
codex plugin marketplace upgrade buildos
codex plugin add buildos@buildos
```

**Installed before December 21, 2026?** The plugin moved here. Run
`claude plugin marketplace remove buildos` (or `codex plugin marketplace remove buildos`), then
install it again with the commands above.

## Other apps and help

ChatGPT, Claude, Gemini and others connect without this plugin:
[build-os.com/integrations](https://build-os.com/integrations). Something not working? Open an issue
here.

[Privacy](https://build-os.com/privacy) · [Terms](https://build-os.com/terms)
