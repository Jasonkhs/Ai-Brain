# AI Brain — Notion 备份仓库

> **来源**：Notion 工作区「AI Brain」，由接入的 agent 定期导出。
> **Notion 是唯一权威来源，本仓库只是静态快照**：快照不会随 Notion 自动更新，agent 不要从这里读取规则，统一以 Notion 为准。
> 本仓库包含个人上下文（用户画像、本机路径、工作记录等），**必须保持 Private，不要公开**。

## 用途

每周把 Notion「AI Brain」的全部内容（页面 + 数据库）导出为 Markdown / CSV 快照，提交到这里做备份。用途不限 DSH——任何需要留存 Notion 内容的场景都以此为准。

## 结构

| 路径 | 对应 Notion 内容 |
| --- | --- |
| [00-Boot.md](00-Boot.md) | Boot：读取协议、路由表、写回规则、权限边界 |
| [00-Boot-附录.md](00-Boot-附录.md) | Boot 附录：写回规则的细节与权限边界（收尾或写入时读） |
| [01-Context.md](01-Context.md) | 01 Context：用户画像与偏好 |
| [02-Playbooks/](02-Playbooks/README.md) | 02 Playbooks：8 个 Playbook |
| [03-Reference/](03-Reference/README.md) | 03 Reference：资料库 |
| [04-Projects.csv](04-Projects.csv) | 04 Projects：项目库 |
| [05-Decisions.csv](05-Decisions.csv) | 05 Decisions：决策日志 |
| [06-Agent-Log.csv](06-Agent-Log.csv) | 06 Agent Log：agent 工作记录 |
| [07-Agent-接入指令.md](07-Agent-接入指令.md) | 07 Agent 接入指令 |
| [08-Agent-分工.md](08-Agent-分工.md) | 08 Agent 分工 |
| [09-Tasks.csv](09-Tasks.csv) | 09 Tasks：任务单库 |
| [tools/dsh-notion-mcp/](tools/dsh-notion-mcp/README.md) | DSH 的 Notion MCP bundle（读取/写入用的工具） |

## 更新方式

每周自动：由 DSH 定时任务唤起一个会话，用 `mcp__notion__*` 工具重新导出全部页面与数据库，覆盖本目录后 commit + push（提交者标注 `dsh`）。

手动：让任一已接入 Notion 的 agent 重新导出并推送；或用 Notion 自带 Export（Markdown & CSV，含子页面）覆盖本目录后提交。

## 导出明细

- 页面导出为 Markdown（每个文件顶部附 Notion 原页链接）。
- 数据库导出为 CSV（UTF-8 带 BOM，Excel 可直接打开）。
- 未导出：数据库的视图配置、评论、页面内嵌附件。

## 工具说明（tools/dsh-notion-mcp）

DSH 里接入 Notion 的 MCP bundle（`@notionhq/notion-mcp-server`，stdio + `NOTION_TOKEN`）。使用时把 `cordis.patch.yml` 里的 `NOTION_TOKEN` 换成自己的 Notion 内部集成 token；`command`/`cwd` 里的绝对路径是本机专用，换机器要相应调整。详见 [tools/dsh-notion-mcp/README.md](tools/dsh-notion-mcp/README.md)。
