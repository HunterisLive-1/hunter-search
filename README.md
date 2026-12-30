# Hunter Search

Web search for AI agents. Gives Claude Code, Cursor and any other agent that speaks MCP two tools:

- **`web_search`**: the live web, news, pictures and videos, with the passages from the top pages that answer the question.
- **`read_page`**: one page as clean text, or only the parts that answer your question.

**Free searches every day, no card.** More than that costs from ₹70 per 1,000, paid once in rupees by UPI or card, with no monthly plan. [Prices](https://docs.hunterai.in/pricing) and [how they compare with six others](https://docs.hunterai.in/compare).

## 1. Get a key

Sign in at [developer.hunterai.in](https://developer.hunterai.in/login) with Google or your e-mail, open **API keys** and make one. It starts with `hk_live_`.

## 2. Add it

### Claude Code, as a plugin

It asks for the key and keeps it in Claude Code's credential store.

```text
/plugin install hunter-search --marketplace HunterisLive-1/hunter-search
```

### Claude Code, in one line

```bash
claude mcp add --scope user --transport http hunter-search https://developer.hunterai.in/mcp --header "Authorization: Bearer YOUR_KEY"
```

### Cursor

In `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "hunter-search": {
      "url": "https://developer.hunterai.in/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

### Any other agent

A remote MCP server at `https://developer.hunterai.in/mcp`, transport "Streamable HTTP", with the header `Authorization: Bearer YOUR_KEY`.

## 3. Use it

Just ask:

> What changed in the latest Node.js release?

> Find the current GST rate on air conditioners and name your source.

## Without MCP

It is a plain HTTP API too:

```bash
curl https://developer.hunterai.in/v1/search \
  -H "Authorization: Bearer YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "electric scooter battery life", "max": 5, "content": true}'
```

[Documentation](https://docs.hunterai.in/quickstart) · [For agents: llms.txt](https://docs.hunterai.in/llms.txt) · [OpenAPI](https://docs.hunterai.in/openapi.json)

## Questions

Write to us from the [contact page](https://developer.hunterai.in/contact), or open an issue here.

Made by [The Hunter AI](https://developer.hunterai.in). The files in this repository are under the MIT licence; the search service has its own [terms](https://developer.hunterai.in/terms).
