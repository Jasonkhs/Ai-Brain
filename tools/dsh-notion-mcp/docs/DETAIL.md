# Notion MCP

Connects the official `@notionhq/notion-mcp-server` to DeepSeek Harness through `@deepseek-ai/dsh-mcp-client` over stdio.

## What it does

- Runs the local Notion MCP server with the bundled Node runtime.
- Registers its tools as `mcp__notion__*` (search, fetch pages, databases, comments, updates).
- Authenticates with a Notion internal integration token through the `NOTION_TOKEN` environment variable.

## Setup requirements

- The integration must be connected (Connections → add integration) to every Notion page it should read or edit, including the shared AI Brain page.
- The token lives in `cordis.patch.yml` inside this bundle; rotate it by editing that file and reinstalling the bundle.

## Known limitations

- Read/write scope is limited to pages shared with the integration.
- Hosted OAuth mode of `https://mcp.notion.com/mcp` is not supported by the DSH MCP client bridge.
