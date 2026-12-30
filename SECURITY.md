# Security policy

Report a vulnerability in this server, the ReplenishRadar API it calls, the Claude plugin in `claude-plugin/`, the Cursor and Grok plugin in `cursor-plugin/` or the Gemini CLI extension to security@replenishradar.com. Please do not open a public issue for it.

Our full policy, including what is in scope and how we acknowledge reports, is at https://replenishradar.com/security.

## How the server handles your key

- The server is a bridge: it reads your API key from the `REPLENISHRADAR_API_KEY` environment variable and sends each tool call with that key to `https://api.replenishradar.com/api/mcp/call` (or to another https address on replenishradar.com, if you set `REPLENISHRADAR_API_URL`; any other host is refused at start, apart from localhost for development). It follows no redirect, stores nothing and sends nothing anywhere else. If the key is not a single line of plain characters it stops at start, without printing the key.
- Keys are scoped to one organization. A read-only key cannot call write tools, and what a key can do is set when it is created in ReplenishRadar, not by the agent.
- Purchase orders created through the server start as drafts. Sending one to a supplier requires it to be approved first.
- Revoke a key at any time in ReplenishRadar under Settings > Apps and AI, in the API keys section.
