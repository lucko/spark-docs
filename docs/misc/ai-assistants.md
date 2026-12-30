---
id: Using-AI-assistants
title: Using AI assistants
---

[spark2json](https://github.com/lucko/spark2json) includes an [MCP Server](https://modelcontextprotocol.io), which lets an AI assistant read your spark reports and help work out what's causing lag. It runs on your computer, not your Minecraft server.

:::caution Experimental

This feature is experimental and may contain bugs. AI assistants can make mistakes, so check what they tell you in the [viewer](../Using-the-viewer) before acting on it. Anything the assistant reads from a report is sent to your AI provider.

:::

## Setup

You'll need [Node.js](https://nodejs.org) 22.12 or newer. Then add the server to your assistant:

```bash
# Claude Code
claude mcp add --scope user spark2json -- npx -y @lucko/spark2json mcp

# Codex
codex mcp add spark2json -- npx -y @lucko/spark2json mcp

# Gemini CLI
gemini mcp add -s user spark2json npx -y @lucko/spark2json mcp
```

Using something else? Add a local (stdio) MCP server with the command `npx -y @lucko/spark2json mcp`. See the [spark2json README](https://github.com/lucko/spark2json#mcp-server) for more, including how to read local files.

## Example prompts

Your assistant should use spark2json automatically. If it tries to open the link as a web page instead, ask it to "use spark2json".

Include a link to your report in the prompt, for example:

* `Why is my server lagging? https://spark.lucko.me/abc123`
* `Which plugins are using the most time on the Server thread? https://spark.lucko.me/abc123`
* `How much time is spent loading chunks, and what's causing it? https://spark.lucko.me/abc123`
* `What's using the most memory in this heap summary? https://spark.lucko.me/abc123`
