# wosledon/Hetu

⭐ 14 · C# · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/wosledon/Hetu) · [官网](https://wosledon.github.io/Hetu/) · 个人维护 · 中文 README

**本地优先的 AI 知识与 Agent 工作台**

桌面应用（Tauri 2 + ASP.NET Core 后端），将 Markdown 笔记、对话与编码会话写入同一本地数据库（SQLite/PostgreSQL），在此之上提供向量语义检索、知识图谱、Wiki 生成、长期记忆、看板任务与可视化工作流。Code 会话提供隔离 worktree、PTY 终端、逐行 diff、检查点回滚与 gh/glab 的 PR 操作。无账号、无遥测，模型调用仅发往用户配置的 provider；fat 安装包自带 .NET 11 运行时，slim 包需系统已装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 笔记/对话/代码变更共用一个本地数据库，检索与 Agent 共享同一上下文
- Code 会话：隔离 worktree、PTY 终端、diff、检查点回滚与 PR
- 知识功能：分块嵌入、语义搜索、知识图谱、Wiki 生成
- MCP 服务器、技能、Agent 预设与工作流接入同一 Agent 循环

## 适用场景

- 在本地管理 Markdown 笔记并做语义检索与知识图谱组织
- 让 Agent 执行编码任务并查看 diff、回滚检查点
- 把看板任务交给 Agent 自动执行
- 配置多个 provider 管理对话/编码/嵌入等场景的默认模型

## 场景标签

`编码 Agent` `知识库管理` `知识图谱` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L5:  A local-first AI knowledge &amp; agent workspace.
> L19: Hetu is a desktop app with a local backend: write Markdown notes, ask an agent to work through a problem, and let C
> L73: |**Agent workspace**|Sessions and topics, SSE streaming, tool approvals, five permission modes, send queue, mid-run

## 星数曲线

```mermaid
xychart-beta
    title "wosledon/Hetu 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-30"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-01 13 → 2026-12-30 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9f5879de5b22` · [字段定义](../../DATASET.md)*
