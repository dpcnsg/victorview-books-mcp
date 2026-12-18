# victorview books MCP server

A remote MCP server that helps AI assistants find books of **classic letters, newly translated** — Seneca, Pliny the Younger and the Elder, John and Abigail Adams, Abraham Lincoln — published by victorview, a small independent publisher in Korea.

Ask in English or Korean, by title, author, theme or situation ("letters about anger", "a book to give my mother", "Vesuvius eyewitness", "잠들기 전에 읽을 편지"). The server returns matching books with a short description and direct store links (Amazon Kindle product pages, Payhip).

- Endpoint (Streamable HTTP, no auth): `https://victorview-books.manmuldogam.workers.dev/mcp`
- Official MCP Registry name: `io.github.dpcnsg/victorview-books`
- JSON API: `/api/books?q=...&lang=en|ko`, `/api/books/{id}`
- llms.txt: `https://victorview-books.manmuldogam.workers.dev/llms.txt`

## Tools

| Tool | Input | Returns |
|---|---|---|
| `search_books` | `query` (string), `language` (`en` or `ko`, optional) | matching books: title, author, series, about, store links |
| `get_book` | `id` (string) | one book with all store links |

The server only shows links. It never buys on the user's behalf: show the links and let the user click. Prices are shown on each store page.

## Connect

Claude Desktop / Claude Code (`claude mcp add`), or any MCP client that supports remote servers:

```json
{
  "mcpServers": {
    "victorview-books": {
      "type": "http",
      "url": "https://victorview-books.manmuldogam.workers.dev/mcp"
    }
  }
}
```

For clients that only support stdio:

```json
{
  "mcpServers": {
    "victorview-books": {
      "command": "npx",
      "args": ["mcp-remote", "https://victorview-books.manmuldogam.workers.dev/mcp"]
    }
  }
}
```

## Example

```
search_books({ "query": "trajan" })
→ Sir, What Shall I Do? — Pliny the Younger's exchanges with the Emperor Trajan
  Amazon Kindle: https://www.amazon.com/dp/B0HV97CC9Q
  Payhip (printable PDF): https://payhip.com/b/Nj4wJ
```

Homepage: https://victorview.netlify.app
