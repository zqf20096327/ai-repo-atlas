# CharlieJamesGwapo/project-memory-mcp

⭐ 4 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/CharlieJamesGwapo/project-memory-mcp) · 个人维护

**本地 Rust+SQLite 项目记忆 MCP 服务器：跨 AI 会话留存项目决策与上下文**

以本地 stdio MCP 服务器形式运行的项目记忆工具，用 SQLite 明文存储项目笔记、决策历史、交接记录与来源，提供 16 个 MCP 工具、资源视图与提示词。检索为确定性词面匹配（可选按词项排序），上下文按字节预算（默认 16,000 字节、8 条记录）截取并报告未纳入项。附 Tauri+React 桌面端 Studio 以只读方式浏览档案，以及 CLI 独立查询；支持只读模式、备份与档案检查。无遥测、无需付费模型 API，模型由用户所接的 AI 客户端提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 SQLite 存储，无遥测、无需付费模型 API 或托管服务
- 16 个 MCP 工具及资源视图与可复用提示词，支持只读模式（10 个读工具）
- 确定性词面检索与字节预算控制（默认 16,000 字节/8 条记录）
- Tauri+React 桌面端 Studio 只读浏览档案并组合 Markdown 简报

## 适用场景

- 在新 AI 会话中恢复项目背景与此前决策依据
- 在可见字节预算内为 AI 客户端检索相关项目上下文
- 记录决策、交接与审计历史供团队回溯
- 不启动模型时用 CLI 查询项目记录与简报

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: A local Rust + SQLite MCP server, a focused developer workflow pack, and an
> L46: hosted service. Your AI client supplies the model and any code tools or agents.
> L54: 2. Connect the executable as a local stdio MCP server. Use absolute paths and

## 星数曲线

```mermaid
xychart-beta
    title "CharlieJamesGwapo/project-memory-mcp 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-12"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-06 4 → 2026-12-12 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1dfaa5c06f2f` · [字段定义](../../DATASET.md)*
