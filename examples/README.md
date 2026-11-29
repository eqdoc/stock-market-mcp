# Config files

Each folder holds the entry to add for one app. If your file already has other servers, add the `eqdoc` entry beside them.

| App | File to edit | Example |
|---|---|---|
| Cursor | `~/.cursor/mcp.json` or `.cursor/mcp.json` in a project | [`cursor/mcp.json`](cursor/mcp.json) |
| VS Code (GitHub Copilot, agent mode) | `.vscode/mcp.json` | [`vscode/mcp.json`](vscode/mcp.json) |
| Gemini CLI | `~/.gemini/settings.json` | [`gemini-cli/settings.json`](gemini-cli/settings.json) |
| Antigravity | `mcp_config.json` | [`antigravity/mcp_config.json`](antigravity/mcp_config.json) |
| A client that only speaks stdio | its MCP config | [`stdio/mcp.json`](stdio/mcp.json) |

Command-line apps:

```
claude mcp add --transport http eqdoc https://mcp.eqdoc.com/mcp
codex mcp add eqdoc --url https://mcp.eqdoc.com/mcp
```

Claude, ChatGPT and Perplexity are set up inside the app: see the Quick start in the main README.
