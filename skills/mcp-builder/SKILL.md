---
name: mcp-builder
description: Build and configure MCP (Model Context Protocol) servers and integrations. Use when setting up new MCP tools, connecting external APIs, or building custom AI agent capabilities.
---

# MCP Server Builder

## What is MCP?
Model Context Protocol (MCP) enables AI assistants to interact with external tools and services. MCP servers expose tools that Claude can call.

## MCP Server Structure

### TypeScript Server (Recommended)
```
my-mcp-server/
  src/
    index.ts          # Main server entry
    tools/             # Tool definitions
    resources/         # Resource providers
  package.json
  tsconfig.json
```

### Basic Server Template
```typescript
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';

const server = new Server({
  name: 'my-server',
  version: '1.0.0',
}, {
  capabilities: {
    tools: {},
    resources: {},
  },
});

// Define a tool
server.setRequestHandler('tools/list', async () => ({
  tools: [{
    name: 'my_tool',
    description: 'Does something useful',
    inputSchema: {
      type: 'object',
      properties: {
        query: { type: 'string', description: 'Search query' },
      },
      required: ['query'],
    },
  }],
}));

// Handle tool calls
server.setRequestHandler('tools/call', async (request) => {
  if (request.params.name === 'my_tool') {
    const { query } = request.params.arguments;
    // Do work here
    return { content: [{ type: 'text', text: `Result for: ${query}` }] };
  }
});

// Start server
const transport = new StdioServerTransport();
await server.connect(transport);
```

## Configuration

### Claude Code Settings
MCP servers are configured in `.claude/settings.local.json` or `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "my-server": {
      "command": "node",
      "args": ["path/to/server/dist/index.js"],
      "env": {
        "API_KEY": "your-key-here"
      }
    }
  }
}
```

### Common MCP Servers

#### Perplexity (Research)
- Deep web research and fact-checking
- Install via: `npx @anthropic/create-mcp-server`

#### Playwright (Browser)
- Browser automation, testing, scraping
- Install: `npm install @anthropic/mcp-playwright`

#### Firecrawl (Web Crawling)
- URL crawling and content extraction
- Requires API key from firecrawl.dev

#### GLIF (AI Images)
- AI image generation
- Requires GLIF API key

## Building Custom MCP Servers

### Steps
1. `npm init -y && npm install @modelcontextprotocol/sdk`
2. Define tools with clear descriptions and JSON schemas
3. Implement handlers with proper error handling
4. Test locally: `echo '{"method":"tools/list"}' | node dist/index.js`
5. Add to Claude settings

### Best Practices
- Use descriptive tool names and descriptions
- Validate all inputs with JSON Schema
- Return structured, useful error messages
- Add rate limiting for external API calls
- Store API keys in environment variables, never hardcoded
- Use TypeScript for type safety
- Add logging for debugging

## Debugging
- Check `~/.claude/logs/` for MCP connection errors
- Test tools individually with JSON-RPC messages
- Use `MCP_DEBUG=1` environment variable for verbose output
