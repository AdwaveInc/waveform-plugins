---
name: waveform
description: Build landing pages and websites with Waveform from a brief, then revise, download or publish them. Use when the user asks for a landing page, web page or small site, wants to change or publish a Waveform page, or asks about a Waveform job.
---

# Waveform

Waveform turns a brief into a designed, built and browser-checked landing page or site. You use it
through the `waveform` MCP server. Its tool list and each tool's schema are authoritative; read the
server's instructions when you connect.

## Add the server

Add this under `mcp.servers` in your OpenClaw config:

```json
"waveform": {
  "url": "https://getwaveform.com/mcp",
  "transport": "streamable-http",
  "auth": "oauth"
}
```

Then sign in with `openclaw mcp login waveform`. Your browser opens Waveform's consent page for the
workspace active in your Waveform studio session. Review the access and approve it. Signing in
never starts paid work.

## Use it

1. Call `identity_get` first to see the workspace and what this sign-in may do.
2. Create a page with `generation_create` from the user's brief, with the names, numbers and main
   action they want kept. Follow it with `generation_watch` until it finishes.
3. Show the user the designs and the preview link. Ask for changes in words with
   `generation_create` and the revision id as `parentId`.
4. Download the source, or publish only when the user asks.

Your first page is free to build and download. Guides: https://getwaveform.com/docs/agent-quickstart
and https://getwaveform.com/docs/agent-clients. Privacy: https://getwaveform.com/privacy.
