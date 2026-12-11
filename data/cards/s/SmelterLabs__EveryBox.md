# SmelterLabs/EveryBox

⭐ 3 · TypeScript · 推送 2026-12-09 · [GitHub](https://github.com/SmelterLabs/EveryBox) · 组织维护

**多账号邮箱与日历合一的 Windows 桌面客户端，带本地私有 AI**

基于 Electron 的 Windows 邮件与日历客户端，支持 Gmail OAuth、通用 IMAP/SMTP 和 Classic Outlook COM/MAPI 桥接，通过 Workspaces 与账号焦点开关统一过滤邮件和日历。AI 部分提供双速架构：Fast Sorter 决策层负责分类与优先级标记，写作层用于语音风格匹配的草稿，后端可选本地 Ollama/LM Studio、已有 CLI 订阅或自有 API key。内置本地 MCP 服务器向 Claude Desktop、Cursor 等 agent 提供只读访问；数据存于本地 SQLite，凭据经 Windows DPAPI 加密。提供 GitHub Releases 安装包，也可从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账号 Gmail/IMAP/Outlook 统一收件箱与合并日历，Ctrl+1..9 工作区切换
- 双速私有 AI：Fast Sorter 分类 + 语音人设草稿，支持 Ollama/LM Studio 本地推理
- 内置 MCP 服务器，供 Claude Desktop/Cursor 等 agent 只读访问邮件与日历
- Habit Learning 本地学习习惯并建议 Autopilot 规则，带 Human Safety Lock

## 适用场景

- 在同一个客户端管理多个 Gmail/IMAP/Outlook 账号与日历
- 从 Classic Outlook 迁移到本地优先的桌面邮件客户端
- 用本地模型对收件箱做分类、摘要与草稿而不经过第三方云
- 让本地 AI agent 通过 MCP 查询邮件与日程

## 场景标签

 · 领域:效率/办公工具

## 证据(README 行号)

> L3:  Every inbox and calendar in one calm Windows desktop app — with multi-account focus toggles, fast private AI, Habit
> L73: - **Flexible AI Backends (\$0 Extra Cost):** Run 100% locally via **Ollama**, **LM Studio**, or any local OpenAI-co

## 星数曲线

```mermaid
xychart-beta
    title "SmelterLabs/EveryBox 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `eb6a4e77bb01` · [字段定义](../../DATASET.md)*
