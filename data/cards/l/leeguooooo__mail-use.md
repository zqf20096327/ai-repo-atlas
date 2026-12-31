# leeguooooo/mail-use

⭐ 48 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/leeguooooo/mail-use) · 个人维护 · 中文 README

**让 AI agent 通过 CLI/MCP 读写、搜索、整理多账号邮箱**

一个面向 AI agent 的邮件命令行工具，读取、搜索、发送、移动、标记和删除 Gmail、QQ、163、Outlook 及任意 IMAP/SMTP 邮箱中的邮件。所有命令输出带 success/error_code 的 JSON 契约；删除/发送等破坏性操作默认 dry-run 预览，需 --confirm 才执行。提供 MCP server（16 个工具）、Claude Code/Cursor 技能安装方式、常驻 daemon 连接池与本地 SQLite 缓存，并对 Gmail 与 QQ/163/Outlook 的搜索差异做了显式提示。分类决策明确交由调用方 AI 完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 删除/发送/移动/标记默认返回 dry-run 预览，需 --confirm 才生效
- 固定 JSON 契约：success 字段与固定 error_code 集合
- 常驻 daemon 连接池 + SQLite 缓存，5 次 list 从 25s 降至 0.83s
- MCP server 输出 16 个工具的即贴配置，支持 Claude Desktop/Code 与 Cursor

## 适用场景

- 让 Claude Code 或 Cursor 通过 MCP 直接查收和整理我的邮箱
- 批量预览并确认移动/删除邮件的清理流程
- 在 agent 会话间共享一个本地 daemon，减少重复 IMAP 连接

## 场景标签

 · 领域:开发者工具/agent 工具链

## 证据(README 行号)

> L16: Part of the `*-use` family — small tools that each give an agent
> L38: - **MCP too.** `mail-use mcp config --json` prints a paste-ready entry; the server
> L252: Mail classification belongs to the calling AI. `mail-use cleanup --limit 50 --json`

## 星数曲线

```mermaid
xychart-beta
    title "leeguooooo/mail-use 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-12-01 48 → 2026-12-31 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `88a267e7afd7` · [字段定义](../../DATASET.md)*
