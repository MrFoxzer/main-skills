# MCP Server Connections

MCP (Model Context Protocol) servers extend Claude's capabilities with external tools. Configure in `.claude/settings.local.json` under `"mcpServers"`.

## Recommended MCP Servers

### Claude in Chrome
- **Purpose**: Browser automation for web tasks
- **Use when**: Interacting with web pages, filling forms, taking screenshots, reading page content
- **Setup**: Install Chrome extension, connects automatically

### Playwright
- **Purpose**: Headless browser testing and scraping
- **Use when**: E2E tests, web scraping, automated browser workflows, screenshot capture
- **Setup**: `npm install @anthropic/mcp-playwright`

### Perplexity
- **Purpose**: Deep web research and fact-checking
- **Use when**: Need current information, research tasks, verifying facts
- **Setup**: Requires Perplexity API key in env

### Firecrawl
- **Purpose**: Web crawling and structured data extraction
- **Use when**: Crawling multiple pages, extracting structured data from websites
- **Setup**: Requires API key from firecrawl.dev

### GLIF
- **Purpose**: AI image generation and visual assets
- **Use when**: Need generated images, logos, visual content
- **Setup**: Requires GLIF API key

### Canva
- **Purpose**: Design creation and editing
- **Use when**: Creating presentations, social media posts, marketing materials
- **Setup**: Connect via MCP registry

## Config Template

```json
{
  "mcpServers": {
    "server-name": {
      "command": "node",
      "args": ["path/to/server/dist/index.js"],
      "env": {
        "API_KEY": "your-key-here"
      }
    }
  }
}
```

## Finding More MCP Servers

Use the MCP registry search tool to discover available connectors:
- Search by keyword (e.g., "slack", "jira", "calendar")
- Connect directly from search results
- Servers are session-scoped and auto-connect on startup
