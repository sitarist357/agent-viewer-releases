# Agent Viewer — releases

Downloads for **Agent Viewer**, a VS Code extension and Claude Code plugin for reviewing what coding agents (and you) changed: per session, turn, subagent and tool call, with staging, discarding, committing and sending feedback back to the agent.

Agent Viewer was called **Agent Review** up to version 0.1.0.

This repository contains release builds only. The source code is not public.

## Install

**VS Code extension** (also Cursor, Windsurf, VSCodium, Antigravity):

- From the VS Code Marketplace or Open VSX (search "Agent Viewer", extension `sitarist.agent-viewer`), or
- download the `.vsix` for your platform from [Releases](../../releases) and run **Extensions: Install from VSIX…**.

**Claude Code plugin** (records Claude Code's edits for review):

```
/plugin marketplace add sitarist357/agent-viewer-releases
/plugin install agent-viewer@agent-viewer
```

Verify downloads against `SHA256SUMS` in each release.

## Upgrading from Agent Review

Install Agent Viewer and uninstall the Agent Review extension. On its first start Agent Viewer moves your recordings, settings and installed hooks over. If you used the old Claude Code plugin, remove it in Claude Code with `/plugin uninstall agent-review@agent-review` and `/plugin marketplace remove agent-review`, then install the plugin as shown above.

## Issues

Questions, bugs and licensing enquiries: [open an issue](../../issues).

## License

Copyright (c) 2026 sitarist. All rights reserved. See [LICENSE](LICENSE).
