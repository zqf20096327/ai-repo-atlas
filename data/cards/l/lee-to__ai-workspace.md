# lee-to/ai-workspace

⭐ 61 · Rust · MIT · 推送 2026-10-30 · [GitHub](https://github.com/lee-to/ai-workspace) · 个人维护

**为 AI 编码 agent 提供跨项目共享上下文的 CLI 与 MCP 服务器**

一个 Rust 编写的 CLI 与 MCP 服务器，让 Claude Code、Cursor 等 AI 编码 agent 在多个相关项目间共享文件、目录与笔记，免于复制粘贴或软链接。核心机制：项目注册到同一分组，通过 CLI 显式 share/note，agent 经 18 个默认 MCP 工具读取共享上下文；内置 Rust-only CodeGraph MVP，将源码符号与调用关系索引进 SQLite 供 agent 查询；默认隐藏凭据类路径、禁用文件写入，需环境变量显式开启。可选云同步将快照推到 PostgreSQL 并暴露只读 hosted MCP 端点。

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

- 18 个默认 MCP 工具：共享文件读取、全文搜索（FTS5/bm25）、服务图谱与事件
- Rust-only CodeGraph：符号/调用关系索引进 SQLite，经 MCP 暴露
- 默认隐藏 .env/.ssh 等凭据路径，文件写入默认禁用、需显式开启
- 通过提交 .ai-workspace.json 与团队共享工作区配置

## 适用场景

- 多个微服务项目共享 API schema 与部署约定给 agent
- 让 agent 在改动前查询跨项目依赖与调用关系
- 团队通过仓库内配置文件统一 agent 的项目上下文

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: AI Workspace fixes that. It's a lightweight CLI + MCP server that lets you share files, directories, and notes acros
> L78: That's it. The agent now has access to 18 MCP tools by default: `workspace_context`, `project_context`, `workspace_

## 星数曲线

```mermaid
xychart-beta
    title "lee-to/ai-workspace 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-15", "2026-11-16", "2026-12-11"]
    y-axis "stars" 59 --> 62
    line [61, 60, 61, 61]
```

2026-11-12 61 → 2026-12-11 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e64c20ab2a5c` · [字段定义](../../DATASET.md)*
