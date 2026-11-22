# Agent Review — releases

Downloads for **Agent Review**, a VS Code extension and Claude Code plugin for reviewing what coding agents (and you) changed: per session, turn, subagent and tool call, with staging, discarding, committing and sending feedback back to the agent.

This repository contains release builds only. The source code is not public.

## Install

**VS Code extension** (also Cursor, Windsurf, VSCodium, Antigravity):

- From the VS Code Marketplace or Open VSX (search "Agent Review"), once published, or
- download the `.vsix` for your platform from [Releases](../../releases) and run **Extensions: Install from VSIX…**.

**Claude Code plugin** (records Claude Code's edits for review):

```
/plugin marketplace add sitarist357/agent-review-releases
/plugin install agent-review@agent-review
```

The plugin marketplace becomes available with the first release.

Verify downloads against `SHA256SUMS` in each release.

## Issues

Questions, bugs and licensing enquiries: [open an issue](../../issues).

## License

Copyright (c) 2026 sitarist. All rights reserved. See [LICENSE](LICENSE).
