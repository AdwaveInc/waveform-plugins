# Waveform plugins

Plugins that connect AI coding tools to [Waveform](https://getwaveform.com), which designs,
builds and hosts landing pages and sites.

| Client | Folder | Install |
|---|---|---|
| Claude Code | [`claude/`](claude/) | `claude plugin marketplace add AdwaveInc/waveform-plugins`, then `claude plugin install waveform@waveform` |
| Grok Build (formerly Cursor) | [`cursor/`](cursor/) | Open the "Add Waveform to Cursor" link in [`cursor/README.md`](cursor/README.md), or copy `cursor/mcp.json` into `~/.cursor/mcp.json` |
| Gemini CLI | [`gemini-extension.json`](gemini-extension.json) | `gemini extensions install https://github.com/AdwaveInc/waveform-plugins` |
| OpenClaw | [`openclaw/waveform/`](openclaw/waveform/) | Copy the folder into your OpenClaw skills; it shows the MCP config to add |
| Kiro | None: the link adds the MCP server | [![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=waveform&config=%7B%22url%22%3A%22https%3A%2F%2Fgetwaveform.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D) |

Each plugin connects to Waveform's MCP server (`https://getwaveform.com/mcp`) and signs in
with OAuth. This repository holds only the plugin packages; Waveform's app code is not here.

Docs: [connect a client](https://getwaveform.com/docs/agent-clients) ·
[quickstart](https://getwaveform.com/docs/agent-quickstart) ·
[MCP reference](https://getwaveform.com/mcp-reference)

Privacy: https://getwaveform.com/privacy · Support: https://getwaveform.com/contact or support@getwaveform.com · License: MIT
