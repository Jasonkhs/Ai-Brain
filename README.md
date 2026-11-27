# AI Brain

> 来源:Notion 工作区「AI Brain」,由 zcode 于 2026-11-27 导出。
> **Notion 是唯一权威来源,本仓库只是静态快照**:快照不会随 Notion 自动更新,agent 不要从这里读取规则。
> 本仓库包含个人上下文(用户画像、本机路径等),**必须保持 Private**,不要公开。

## 结构

| 文件 | 对应 Notion 内容 |
| --- | --- |
| [00-Boot.md](00-Boot.md) | Boot:读取协议、路由表、写回规则、权限边界 |
| [01-Context.md](01-Context.md) | 01 Context:用户画像与偏好 |
| [02-Playbooks/](02-Playbooks/README.md) | 02 Playbooks:7 个 Playbook |
| [03-Reference/](03-Reference/README.md) | 03 Reference:资料库 |
| [04-Projects.csv](04-Projects.csv) | 04 Projects:项目库 |
| [05-Decisions.csv](05-Decisions.csv) | 05 Decisions:决策日志(导出时为空) |
| [06-Agent-Log.csv](06-Agent-Log.csv) | 06 Agent Log:agent 工作记录 |
| [07-Agent-接入指令.md](07-Agent-接入指令.md) | 07 Agent 接入指令 |
| [08-Agent-分工.md](08-Agent-分工.md) | 08 Agent 分工 |

## 导出明细

- 导出时间:2026-11-27(UTC),通过 Notion MCP 抓取
- 数据库导出为 CSV(UTF-8 带 BOM,Excel 可直接打开)
- 每个页面文件顶部附 Notion 原页链接,便于回到源头
- 未导出:03 Reference 中无正文之外的资料页、数据库的视图配置与评论

## 更新快照

让任一已接入 Notion 的 agent 重新导出并推送即可;或用 Notion 自带 Export(Markdown & CSV,含子页面)覆盖本目录后提交。
