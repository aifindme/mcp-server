# AI Find Me: MCP server

AI Find Me (https://aifindme.com) is a free directory of businesses, most of them online shops. Each business has one fact card,
read from the business's own website: what it does, contact details and official links, and for an online shop what it sells,
products with prices and stock, shipping, delivery, returns and payment methods.

This MCP server lets an AI assistant search the directory and read the fact cards. It is a remote server: there is nothing to
install, and no sign-in or key is needed. Every tool only reads.

This repository holds no code. It describes the server, which runs at AI Find Me.

## Address

| | |
|---|---|
| Endpoint | `https://aifindme.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | none |
| Registry name | `com.aifindme/directory` (official MCP Registry) |

## Tools

| Tool | What it does |
|---|---|
| `search_businesses` | Search the directory by words (a service, product, business name or feature), category, city or country; `shops_only` keeps online shops. |
| `get_business` | Every fact the directory holds about one business: summary, category, address, phone, email, opening hours, official links. |
| `get_products` | For an online shop: the shop facts (platform, price range, currency, shipping countries, delivery time, returns) and its products with prices. |
| `list_new_listings` | Businesses newly listed since a date, newest first; `kind: "shop"` keeps online shops. |
| `list_categories` | The directory's categories, with the key to pass to `search_businesses`. |
| `list_cities` | The cities that have listings, most first, with the value to pass to `search_businesses`. |

## Set it up

**VS Code (GitHub Copilot):** add this to `.vscode/mcp.json` in your project, or to your user settings:

```json
{
  "servers": {
    "aifindme": {
      "type": "http",
      "url": "https://aifindme.com/mcp"
    }
  }
}
```

**Claude Code:**

```bash
claude mcp add --transport http aifindme https://aifindme.com/mcp
```

**Other MCP clients:** add a remote (Streamable HTTP) server with the address `https://aifindme.com/mcp`.

## Use it

Ask your assistant in plain words, for example:

- "Find online shops in the UK that sell linen bedding."
- "What does this shop sell, and what does delivery cost?"
- "Which new web shops were listed in Ireland this week?"

The assistant picks the tools itself: usually `search_businesses` first, then `get_business` or `get_products` for the
businesses you want to know more about.

## More

- Documentation for AI agents: https://aifindme.com/agents
- Privacy: https://aifindme.com/privacy
- Questions: support@aifindme.com

AI Find Me is run by Imfiy B.V., Amsterdam.
