# AI Brain — Notion 备份仓库

> **来源**：Notion 工作区「AI Brain」，由接入的 agent 定期导出。
> **Notion 是唯一权威来源，本仓库只是静态快照**：快照不会随 Notion 自动更新，agent 不要从这里读取规则，统一以 Notion 为准。
> 本仓库包含个人上下文（用户画像、本机路径、工作记录等），**必须保持 Private，不要公开**。

## 目录结构

| 路径 | 内容 |
| --- | --- |
| [AI_Brain_2026-11-30/](AI_Brain_2026-11-30/) | 2026-11-30 快照：17 个页面 + 4 个数据库（dsh 导出） |
| [AI_Brain_2026-11-27/](AI_Brain_2026-11-27/) | 2026-11-27 快照：15 个页面 + 3 个数据库（zcode 导出） |
| [tools/dsh-notion-mcp/](tools/dsh-notion-mcp/README.md) | DSH 的 Notion MCP bundle（读取/写入用的工具） |

## 版本约定（重要）

- **每次备份新建一个 `AI_Brain_<YYYY-MM-DD>/` 文件夹**，把当周完整快照放进去；不覆盖、不改写、不删除旧版本文件夹。
  这样每周的变化都能在仓库里直接按文件夹查看和对比，不需要翻 Git 历史。
- 同一天做第二次备份时，用 `AI_Brain_<YYYY-MM-DD>_2/` 这类后缀区分，仍不覆盖旧文件夹。
- 仓库根目录只放本 README 和 `tools/`；快照内容一律在日期文件夹内。

## 一个快照文件夹里有什么

| 快照内路径 | 对应 Notion 内容 |
| --- | --- |
| `00-Boot.md` | Boot：读取协议、路由表、写回规则 |
| `00-Boot-附录.md` | Boot 附录：写回细节与权限边界（2026-11-29 起拆分出来的子页） |
| `01-Context.md` | 01 Context：用户画像与偏好 |
| `02-Playbooks/` | 02 Playbooks：各 Playbook 及其子页 |
| `03-Reference/` | 03 Reference：资料库 |
| `04-Projects.csv` | 04 Projects：项目库 |
| `05-Decisions.csv` | 05 Decisions：决策日志 |
| `06-Agent-Log.csv` | 06 Agent Log：agent 工作记录 |
| `07-Agent-接入指令.md` | 07 Agent 接入指令 |
| `08-Agent-分工.md` | 08 Agent 分工 |
| `09-Tasks.csv` | 09 Tasks：任务单库（2026-11-28 起） |

各快照按导出当时的 Notion 实际结构生成，早期快照可能缺少后加的页面或数据库。

## 导出明细

- 页面导出为 Markdown，每个文件顶部附 Notion 原页链接。
- 数据库导出为 CSV（UTF-8 带 BOM，Excel 可直接打开）。
- 未导出：数据库的视图配置、评论、页面内嵌附件。

## 更新方式

每周自动：由 DSH 定时任务唤起一个会话，用 `mcp__notion__*` 工具把全部页面与数据库导出到新的 `AI_Brain_<日期>/` 文件夹，然后 commit + push（提交者标注 `dsh`）。

手动：让任一已接入 Notion 的 agent 按同样方式导出到新的日期文件夹；或用 Notion 自带 Export（Markdown & CSV，含子页面）导出后放进新的日期文件夹。

## 工具说明（tools/dsh-notion-mcp）

DSH 里接入 Notion 的 MCP bundle（`@notionhq/notion-mcp-server`，stdio + `NOTION_TOKEN`）。使用时把 `cordis.patch.yml` 里的 `NOTION_TOKEN` 换成自己的 Notion 内部集成 token；`command`/`cwd` 里的绝对路径是本机专用，换机器要相应调整。详见 [tools/dsh-notion-mcp/README.md](tools/dsh-notion-mcp/README.md)。
