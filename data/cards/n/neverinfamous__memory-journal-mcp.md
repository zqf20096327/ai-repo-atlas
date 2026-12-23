# neverinfamous/memory-journal-mcp

⭐ 20 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/neverinfamous/memory-journal-mcp) · [官网](https://adamic.tech/articles/memory-journal-mcp-server) · 个人维护

**给 AI 编码客户端提供加密持久化记忆的 MCP 服务器**

基于 SQLite 的 MCP 记忆服务器：为 Claude、Cursor、Copilot 等 MCP 兼容客户端提供加密的项目记忆，支持多项目动态路由、会话开始时自动组装 briefing（分支/CI/issue/PR 状态、journal 条目、知识图谱枢轴、git 提交）、个人与团队摘要、混合检索与知识图谱，并可挖掘 GitHub 数据（Issues、PR、Actions、里程碑）。通过 npm 包、Docker 镜像或源码运行，支持 stdio 与 HTTP/SSE 传输，HTTP 模式强制文件系统边界、认证与 OAuth（RFC 9728）等安全护栏。面向使用 AI 编码助手的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加密 SQLite 项目记忆，跨 MCP 客户端便携，支持多项目路由
- 会话 briefing 动态组装：仓库状态、journal、团队摘要、14 天知识图谱枢轴
- GitHub 集成：Issues/PR/Actions/Kanban/里程碑与 git 历史挖掘
- stdio 与 HTTP/SSE 双传输，HTTP 模式含三条 fail-closed 安全护栏与 OAuth 2.1

## 适用场景

- 在 Claude、Cursor、Copilot 等 AI 客户端间无缝切换而保留项目记忆
- 让 AI agent 会话开始时自动获取仓库状态与历史决策上下文
- 团队共享项目记忆与协作摘要

## 场景标签

`Agent 记忆` `知识图谱` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L10: > **Your own private, encrypted SQLite project memory — portable across every AI client.** Switch seamlessly betwee
> L14: - **npm Package** - `npm install -g memory-journal-mcp` (or `pnpm add -g memory-journal-mcp`)
> L110: |**Docker**|Replace `"command"` with `"docker"` and add `"args": ["run", "-i", "--rm", "-v", "./data:/app/data", "

## 星数曲线

```mermaid
xychart-beta
    title "neverinfamous/memory-journal-mcp 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-09", "2026-12-23"]
    y-axis "stars" 19 --> 22
    line [20, 21, 20, 20]
```

2026-11-24 20 → 2026-12-23 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `65a2f71a47b3` · [字段定义](../../DATASET.md)*
