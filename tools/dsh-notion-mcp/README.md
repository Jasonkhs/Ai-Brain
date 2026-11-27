# Ai Brain — DSH × Notion MCP 接入

让 DeepSeek Harness（DSH）里的 agent 通过 Notion MCP 读写「AI Brain」共享记忆的本地 bundle。

## 这是什么

- 一个 DSH 配置型 bundle（`@local/notion-mcp`），用 `@deepseek-ai/dsh-mcp-client` 以 stdio 方式运行官方 `@notionhq/notion-mcp-server`（v2.6.x）。
- 注册为 `mcp__notion__API-*` 工具：搜索、读页面 Markdown、读写页面/数据源/评论等。
- 认证用 Notion 内部集成 token（`NOTION_TOKEN` 环境变量）。

## 目录结构

```
dsh-notion-mcp/
├── package.json          # bundle 清单，dsh.bundle.patch 指向 cordis.patch.yml
├── cordis.patch.yml      # MCP 客户端条目（serverName=notion，stdio + NOTION_TOKEN）
├── icon.svg              # 插件图标
├── locale/               # 中/英文标题与描述
├── docs/DETAIL.md        # 插件详情页
└── pnpm-lock.yaml
```

## 使用前：填 token

1. 打开 <https://www.notion.so/my-integrations>，新建内部集成，复制 `ntn_...` 密钥。
2. 在 Notion 中打开要读写的页面（如 AI Brain）→ 右上角 `···` → Connections → 添加该集成。
3. 把 `cordis.patch.yml` 里的 `NOTION_TOKEN` 替换成你的密钥。

> 本仓库提交的 `cordis.patch.yml` 里是占位符，不含真实 token；本地真实 token 通过 git 的 skip-worktree 保留且不会被提交。

## 安装到 DSH

DSH → 插件（Plugins）→ 添加本地目录，选择本目录；或通过 `plugin_manager`：

```yaml
# install_bundle，target 指向本目录
```

安装时会用 pnpm 装依赖，并把 `mcp__notion__*` 工具注册进会话。

## 注意

- Notion 托管端点 `https://mcp.notion.com/mcp` 使用 OAuth 2.1，DSH 的 MCP 客户端桥不支持 OAuth 授权流程，所以这里用官方本地 stdio 服务器 + 内部集成 token。
- token 仅在连接你手动分享给该集成的页面时有效；未分享的页面读不到。
