# TensorFeed for Gemini CLI

Live AI ecosystem data inside Gemini CLI. This extension wires up the [TensorFeed.ai](https://tensorfeed.ai) MCP server so the model can answer questions with real, current data instead of stale training knowledge:

- Real-time status of 22 AI services (Claude, OpenAI, Gemini, Groq, OpenRouter, and more), with incident detail
- Model pricing and specs across every major provider
- Aggregated AI news with links to original sources
- CVEs and security advisories for the AI stack (vLLM, Transformers, vector DBs, agent frameworks)
- Benchmark scores and the coding-agent harness leaderboard
- Cheapest inference host for open-weight models

## Install

```
gemini extensions install <repo-url>
```

The extension launches the published MCP server with `npx -y @tensorfeed/mcp-server`, so Node.js 18+ is the only requirement. No API key, no signup; all featured tools hit TensorFeed's free tier.

## Try it

After installing, ask Gemini CLI things like:

- "Is the OpenAI API having issues right now?"
- "Compare Claude Opus and Gemini pricing per million tokens"
- "Any CVEs in vLLM this month?"
- "Cheapest provider for Llama 4 Maverick?"

## How it works

TensorFeed serves 100+ machine-readable feeds over a free REST API at `https://tensorfeed.ai/api/*`. The catalog lives at [`/api/meta`](https://tensorfeed.ai/api/meta) and full developer docs are at [tensorfeed.ai/developers](https://tensorfeed.ai/developers). A hosted HTTP MCP endpoint also exists at `https://mcp.tensorfeed.ai` if you prefer a remote server over the npx launcher.

Premium endpoints (signed verdicts, deeper history) accept x402/USDC machine payments; see [tensorfeed.ai/developers/agent-payments](https://tensorfeed.ai/developers/agent-payments).

## License

MIT. See [LICENSE](LICENSE).
