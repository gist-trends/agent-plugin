<p align="center"><img src="assets/logo.svg" width="72" alt="Gist"></p>

<h1 align="center">Gist Social Intelligence</h1>

<p align="center">Emerging trends, keywords &amp; content ideas from social conversations.</p>

<p align="center">
  <a href="https://gist.the-alt.co">Website</a> ·
  <a href="https://gist.the-alt.co/docs">Docs</a> ·
  <a href="https://gist.the-alt.co/privacy">Privacy</a> ·
  <a href="https://gist.the-alt.co/terms">Terms</a>
</p>

Trends from what people say on social - keywords & topics with growth metrics, sources and context. This plugin connects your AI agent to the hosted Gist MCP server.

## What's inside

| Part | What it does |
|---|---|
| MCP server `gist` | `https://gist-api.the-alt.co/mcp` (Streamable HTTP). Tools: `keywords` (discover emerging or prevalent trends, with scores, growth, share of voice and intent) and `answers` (cited explanations of what people are saying). |

Sign-in is OAuth: your agent opens a browser to connect your Gist account. No API key goes in any config file. Calls use your Gist credits; cached results are free. [Create an account](https://gist.the-alt.co/signup).

## Install

**Cursor:** add Gist to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project), then sign in when Cursor prompts:

```json
{
  "mcpServers": {
    "gist": { "url": "https://gist-api.the-alt.co/mcp" }
  }
}
```

**Claude Code**

```
/plugin marketplace add gist-trends/agent-plugin
/plugin install gist-social-intelligence@gist-trends
```

**Codex**

```
codex plugin marketplace add gist-trends/agent-plugin
codex plugin add gist-social-intelligence@gist-trends
```

**GitHub Copilot CLI**

```
copilot plugin marketplace add gist-trends/agent-plugin
copilot plugin install gist-social-intelligence@gist-trends
```

**VS Code and other [Agent Plugins](https://agent-plugins.org) clients:** install from source with this repository's URL. In VS Code, run **Chat: Install Plugin From Source**.

**Any MCP client:** add the server directly: `https://gist-api.the-alt.co/mcp`.

## Support

Questions or problems: [gist@the-alt.co](mailto:gist@the-alt.co).

## License

MIT
