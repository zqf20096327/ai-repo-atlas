# antiv/mate

⭐ 113 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/antiv/mate) · [官网](https://antonijevic.rs/mate) · 个人维护

**多 Agent 编排引擎：仪表盘管理、配置与治理生产级 Agent**

基于 Google ADK（可选 LangGraph）的多 Agent 编排与治理引擎，面向在生产环境运行 Agent 层级的团队。核心机制：Agent 配置存储于数据库，通过可视化画布构建层级、修改提示词/模型并即时生效，无需重新部署；提供按 Agent 的 RBAC、美元计价成本追踪、预算警告/阻断、告警与审计日志；附带评测套件（exact match/相似度/LLM-as-Judge）、Playground 对比、Trace Replay、嵌入聊天组件与 OpenAI 兼容 API，每个 Agent 可作为 MCP server 暴露。默认数据库 SQLite，提供 Docker 镜像与源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 数据库驱动的 Agent 配置：画布编辑提示词/模型/层级，改动即时生效并支持一键回滚
- RBAC、美元成本核算、预算阻断、guardrails 与审计日志等生产治理功能
- 评测套件（exact match/相似度/LLM-as-Judge）与回归 webhook、Playground 模型对比
- 50+ LLM 提供商、MCP 协议、OpenAI 兼容 API 与 A2A 接入

## 适用场景

- 不用改代码就能在生产环境调 prompt、换模型、改 Agent 层级
- 按 Agent/项目管控 LLM 成本与预算，配置访问权限
- 上线前跑评测套件，防止 prompt 改动引发回归
- 自托管管理团队的多 Agent 系统并留下审计日志

## 场景标签

`Agent 框架` `多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L1: # MATE — The Command Center for AI Agents
> L59: Without a control layer, every one of those is a code change, a commit, and a redeploy. **MATE is that control laye
> L72: A drag-and-drop canvas where you create agents, draw parent→child connections, and attach tools without writing JSO

## 星数曲线

```mermaid
xychart-beta
    title "antiv/mate 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-27", "2026-12-04", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 109 --> 114
    line [112, 111, 110, 111, 112, 113, 112, 111, 113, 113]
```

2026-11-19 112 → 2026-12-18 113（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `9e5d7392c8fa` · [字段定义](../../DATASET.md)*
