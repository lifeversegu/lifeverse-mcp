# LifeVerse Product Discovery MCP

[简体中文说明](README.zh-CN.md) · [English](README.md)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-lifeversegu-lifeverse-mcp-f0a6de6b/badge.svg)](https://www.tensorblock.co/mcp/servers/github-lifeversegu-lifeverse-mcp-f0a6de6b)

<p align="center">
  <img src="assets/icon.png" width="160" height="160" alt="LifeVerse Product Discovery" />
</p>

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-active-0b8f55)](https://registry.modelcontextprotocol.io/v0.1/servers/com.gufreelancer.lifeverse%2Fpublic-catalog/versions/latest)
[![Glama](https://glama.ai/mcp/connectors/com.gufreelancer.lifeverse/public-catalog/badges/score.svg)](https://glama.ai/mcp/connectors/com.gufreelancer.lifeverse/public-catalog)
[![mcptry](https://mcptry.com/badge/com.gufreelancer.lifeverse/public-catalog)](https://mcptry.com/servers/com.gufreelancer.lifeverse/public-catalog)
[![Remote MCP health](https://github.com/lifeversegu/lifeverse-mcp/actions/workflows/remote-health.yml/badge.svg)](https://github.com/lifeversegu/lifeverse-mcp/actions/workflows/remote-health.yml)
[![Transport](https://img.shields.io/badge/transport-Streamable%20HTTP-5b5bd6)](https://modelcontextprotocol.io/)

Public, read-only MCP server for discovering, searching, inspecting, and
recommending ready-to-use LifeVerse AI products and interactive experiences.

LifeVerse 产品发现 MCP 是一个公开、只读、无需登录的远程服务。支持 AI
智能体查找、搜索、查看和推荐已经上线、可以立即体验的 LifeVerse 产品。

## Connect

| Item | Value |
| --- | --- |
| MCP endpoint | `https://lifeverse.gufreelancer.com/api/mcp` |
| Transport | Streamable HTTP |
| Protocol compatibility | `2025-11-25` and `2026-07-28` |
| Authentication | None |
| Human guide | https://lifeverse.gufreelancer.com/mcp |
| Official Registry name | `com.gufreelancer.lifeverse/public-catalog` |
| Runtime server version | `1.1.1` |
| Registry metadata version | `1.1.2` |

Generic client configuration:

```json
{
  "mcpServers": {
    "lifeverse": {
      "type": "streamable-http",
      "url": "https://lifeverse.gufreelancer.com/api/mcp"
    }
  }
}
```

Clients use different settings screens and configuration file locations. Keep
the endpoint and transport values above unchanged. See
[llms-installation.md](llms-installation.md)
for protocol verification and agent-oriented instructions.

Gemini CLI users can install the repository directly as an extension:

```bash
gemini extensions install https://github.com/lifeversegu/lifeverse-mcp
```

Claude Code users can add the repository as a plugin marketplace and install
the bundled remote connector:

```bash
claude plugin marketplace add lifeversegu/lifeverse-mcp
claude plugin install lifeverse-product-discovery@lifeverse-mcp-marketplace
```

Kimi Code users can install the repository as a plugin:

```text
/plugins install https://github.com/lifeversegu/lifeverse-mcp
```

Qwen Code users can install the portable Agent Plugins v1 package directly:

```bash
qwen extensions install lifeversegu/lifeverse-mcp
```

中国大陆用户也可以从魔搭社区的永久公开页面查看并连接本服务：

- https://modelscope.cn/mcp/servers/lifeverse/lifeverse-product-discovery

## Tools

- `lifeverse_list_products` — list public products that are ready to use.
- `lifeverse_search_products` — search by name, category, purpose, capability,
  or a natural-language Chinese or English need.
- `lifeverse_get_product` — retrieve one product by its public slug.
- `lifeverse_recommend_products` — recommend products for a natural-language
  need or scenario.

The catalog currently contains eleven public products. Responses expose only
public catalog fields. The service does not read or return account, payment,
order, entitlement, review, unpublished-product, or private user data.

The endpoint supports both the established `initialize` flow and the
`2026-07-28` per-request envelope flow, including `server/discover`. The
scheduled health check exercises discovery, tool listing, and a real tool call
under both protocol eras every six hours.

## Discovery surfaces

- Human connection guide: https://lifeverse.gufreelancer.com/mcp
- Compact AI index: https://lifeverse.gufreelancer.com/llms.txt
- Full AI index: https://lifeverse.gufreelancer.com/llms-full.txt
- Domain MCP discovery: https://lifeverse.gufreelancer.com/.well-known/mcp.json
- Hosted server manifest: https://lifeverse.gufreelancer.com/mcp/server.json
- Experimental domain AI Catalog: https://lifeverse.gufreelancer.com/.well-known/ai-catalog.json
- Experimental MCP Server Card: https://lifeverse.gufreelancer.com/api/mcp/server-card
- Repository manifest: [server.json](server.json)
- Portable client snippet: [mcp.json](mcp.json)
- Portable Agent Plugins v1 manifest: [plugin.json](plugin.json)
- Kimi plugin manifest: [kimi.plugin.json](kimi.plugin.json)
- Kimi custom marketplace: [kimi-marketplace.json](kimi-marketplace.json)
- Agent installation instructions: [llms-installation.md](llms-installation.md)
- Claude plugin manifest: [.claude-plugin/plugin.json](.claude-plugin/plugin.json)
- LobeHub owner manifest: [lhm.plugin.json](lhm.plugin.json)
- Official MCP Registry: https://registry.modelcontextprotocol.io/v0.1/servers/com.gufreelancer.lifeverse%2Fpublic-catalog/versions/latest
- ModelScope 魔搭社区: https://modelscope.cn/mcp/servers/lifeverse/lifeverse-product-discovery
- Live mcptry health and playground: https://mcptry.com/servers/com.gufreelancer.lifeverse/public-catalog
- MCPVault listing: https://mcpvault.io/servers/lifeverse-mcp
- Cursor Store listing: https://www.cursor.store/mcp/lifeversegu/lifeverse-mcp
- MCP Harbor listing: https://ai.mcpharbor.dev/servers/com.gufreelancer.lifeverse/public-catalog
- MCP Marketplace listing: https://mcp-marketplace.io/server/com-gufreelancer-lifeverse-public-catalog
- Stork verified-live listing: https://www.stork.ai/mcp/lifeverse-product-discovery
- LobeHub listing: https://market.lobehub.com/s/plugins/lifeversegu-lifeverse-mcp
- AgentShare listing: https://agentshare.dev/registry/166
- Plug and Ship listing: https://plugandship.dev/p/lifeverse-product-discovery
- Glama listing: https://glama.ai/mcp/connectors/com.gufreelancer.lifeverse/public-catalog
- mcpservers.org listing: https://mcpservers.org/servers/lifeversegu/lifeverse-mcp
- mcpub archive registration (live verification and live-only search listing pending): https://mcpub.dev/
- TensorBlock Awesome MCP Servers listing: https://github.com/TensorBlock/awesome-mcp-servers/blob/main/docs/search.md
- AIAnytime Awesome MCP Servers listing: https://github.com/AIAnytime/Awesome-MCP-Servers/blob/main/servers/lifeverse-product-discovery.json

## Retired integrations

- Tencent Yuanqi stopped service on November 9, 2026. The former LifeVerse
  Yuanqi agent and its distribution-channel integrations are no longer
  available. Historical Yuanqi records do not describe a current connection.
  See the [official shutdown notice](https://yuanqi.tencent.com/cl/service-discontinuation).
- The former Walnut listing now redirects away from the LifeVerse entry and is
  no longer counted as a public listing. mcpub preserves an archive
  registration, but LifeVerse is not yet visible in mcpub's live-only search.

## Example requests for an AI agent

- “List the LifeVerse products I can use now.”
- “Find a LifeVerse product that can help me reflect on a difficult decision.”
- “我想改善情绪和自我认知，LifeVerse 里有什么可以立即体验？”
- “推荐适合宠物记录、穿搭建议或人生规划的 LifeVerse 产品。”

## Availability and safety

The endpoint is intended for anonymous discovery traffic and is rate-limited.
It performs no write actions. Product-specific notices returned by the server
remain authoritative, including the investment-information and
non-automated-trading boundaries for applicable experiences.

Please report security issues privately as described in [SECURITY.md](SECURITY.md).

## License and brand

Configuration examples and documentation in this repository are available
under the MIT License. “LifeVerse” and the logo in `assets/` are brand assets
and are not granted for unrelated use by that license.

