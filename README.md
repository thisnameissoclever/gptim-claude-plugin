# GPTim for Claude

Hosted GPTim plugin for ServiceNow development guidance, coding standards, and Server API reference.

## What this repository contains

- `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`: Claude plugin and marketplace metadata.
- `.mcp.json`: Remote Streamable HTTP Model Context Protocol (MCP) server configuration pointing to [https://gptim.snc.guru/mcp](https://gptim.snc.guru/mcp) (`readOnlyHint: true`, unauthenticated public access).
- `skills/gptim/`: ServiceNow GPTim (`SN-GPTim`) skill instructions and Server API discovery guidance.
- `assets/gptim-icon.png`: Square `512x512` directory listing icon.

## Hosted MCP tools

1. `search_guidance`: Hybrid semantic vector and full-text search across the ServiceNow Development Handbook (Chapters 1 through 18) and platform engineering lessons.
2. `search_api_docs`: Signature lookup, global versus scoped application availability checks (`global_only`, `scoped_only`, `both`), and non-invention guardrails for ServiceNow server-side APIs.

## Links

- Service overview: [https://gptim.snc.guru/](https://gptim.snc.guru/)
- MCP endpoint: [https://gptim.snc.guru/mcp](https://gptim.snc.guru/mcp)
- Support: [https://gptim.snc.guru/support](https://gptim.snc.guru/support)
- Privacy Policy: [https://gptim.snc.guru/privacy](https://gptim.snc.guru/privacy)
- Terms of Service: [https://gptim.snc.guru/terms](https://gptim.snc.guru/terms)

## Copyright

ServiceNow Development Handbook guidance and skill content are copyright (c) Tim Woodruff.
