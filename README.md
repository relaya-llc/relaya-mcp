# Relaya MCP Server

Official hosted **Model Context Protocol (Streamable HTTP)** server for [Relaya](https://relaya.online) — connect Claude, Cursor, Windsurf, n8n MCP Client, or custom AI agents to **WhatsApp, Telegram, MAX, VK, and Email** through one secure remote endpoint.

- **Transport:** Stateless Streamable HTTP (`POST /mcp`)
- **International endpoint:** `https://api.relaya.online/mcp`
- **Russia endpoint:** `https://api.relaya.ru/mcp`
- **Security model:** Read-only by default. Outbound write tools (`send_message`, `mark_chat_read`) are hidden until explicitly enabled in your workspace dashboard, enforced by API token scopes, and logged in a redacted audit journal.

## Quick Setup (Claude Desktop / Cursor / Windsurf / n8n)

1. Create a free account at [app.relaya.ru](https://app.relaya.ru) (no credit card required) and connect a WhatsApp, Telegram, MAX, or VK profile.
2. Open workspace settings (**AI Connection / Подключение ИИ**) and enable **MCP**. Keep **Allow sending** off for read-only access, or enable it when your agent needs to reply.
3. Create a scoped API token and add Relaya to your MCP client configuration:

```json
{
  "mcpServers": {
    "relaya": {
      "url": "https://api.relaya.online/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_RELAYA_API_TOKEN"
      }
    }
  }
}
```

> For Russia-region workspaces, use `https://api.relaya.ru/mcp`.

## Available Tools (13)

### Read-only tools (enabled when MCP is turned on)
| Tool | Description |
| --- | --- |
| `list_profiles` | List connected messenger profiles with search and channel filters (`max`, `maxbot`, `telegram`, `telegrambot`, `whatsapp`, `vk`, `email`). |
| `get_profile` | Retrieve details for a single profile. |
| `get_profile_overview` | Get live runtime status and session overview for a profile. |
| `list_contacts` | List contacts associated with a profile. |
| `list_quotas` | Inspect remaining messaging and contact lookup quotas. |
| `list_chats` | List stored Inbox conversations with cursor pagination. |
| `get_messages` | Fetch stored Inbox messages for a specific chat. |
| `get_chat_history` | Read ordered message history (`asc` or `desc`) for a chat. |
| `list_transactions` | List wallet balance ledger transactions. |
| `list_topups` | List account balance top-ups. |
| `get_topup` | Retrieve status and details of a specific top-up. |

### Write tools (opt-in via workspace settings)
| Tool | Description |
| --- | --- |
| `send_message` | Send a message to a chat through the Relaya durable delivery queue. |
| `mark_chat_read` | Mark a conversation as read. |

## Related Links

- Website (International): https://relaya.online
- Website (Russia): https://relaya.ru
- OpenAPI Documentation: https://api.relaya.ru/v1/docs
- n8n Community Node: https://github.com/relaya-llc/n8n-nodes-relaya
- Support: [support@relaya.ru](mailto:support@relaya.ru)
