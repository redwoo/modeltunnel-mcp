# ModelTunnel MCP

One API key for Claude, GPT, Gemini, DeepSeek, GLM, Qwen and more — now callable directly from any MCP client.

ModelTunnel's hosted MCP server lets Claude Code, Cursor, Codex, Cline, Roo Code, Open WebUI, Dify and other agents chat with 20+ models, list the catalogue with live prices, and check the account balance and spend.

- Endpoint: `https://modeltunnel.ai/mcp`
- Transport: Streamable HTTP
- Auth: `Authorization: Bearer sk-mt-...` — create a key at <https://modeltunnel.ai/keys>
- Website: <https://modeltunnel.ai>
- Registry: [`io.github.redwoo/modeltunnel`](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.redwoo/modeltunnel)
- Glama: [ModelTunnel connector](https://glama.ai/mcp/connectors/ai.modeltunnel/model-tunnel)

[![ModelTunnel MCP connector](https://glama.ai/mcp/connectors/ai.modeltunnel/model-tunnel/badges/score.svg)](https://glama.ai/mcp/connectors/ai.modeltunnel/model-tunnel)

## Tools

| Tool | What it does |
| --- | --- |
| `chat` | Send a prompt to any ModelTunnel model (or `auto`) and get the reply. Billed per token. |
| `list_models` | List models with provider, context window, capabilities and price per 1M tokens. |
| `get_balance` | Current account balance (USD) and subscription plan. |
| `get_usage` | Spend and tokens per model over the last N days. |

## Setup

### Claude Code

```bash
claude mcp add --transport http modeltunnel https://modeltunnel.ai/mcp \
  --header "Authorization: Bearer sk-mt-YOUR_KEY"
```

### Cursor / Cline / Roo Code

Add to the client's `mcp.json`:

```json
{
  "mcpServers": {
    "modeltunnel": {
      "type": "streamable-http",
      "url": "https://modeltunnel.ai/mcp",
      "headers": {
        "Authorization": "Bearer sk-mt-YOUR_KEY"
      }
    }
  }
}
```

### Codex

```toml
[mcp_servers.modeltunnel]
url = "https://modeltunnel.ai/mcp"
bearer_token_env_var = "MODELTUNNEL_API_KEY"
```

Then export `MODELTUNNEL_API_KEY=sk-mt-...` in the environment where Codex runs.

### Raw HTTP

```bash
curl https://modeltunnel.ai/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer sk-mt-YOUR_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Privacy

The MCP server receives the prompts you send through the `chat` tool and forwards them to the selected model provider to produce a reply. It does not store prompt content. Balance and usage tools return aggregate account data. See <https://modeltunnel.ai/privacy>.

## License

MIT
