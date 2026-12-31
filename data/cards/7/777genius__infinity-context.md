# 777genius/infinity-context

⭐ 10 · Python · Apache-2.0 · 推送 2026-10-28 · [GitHub](https://github.com/777genius/infinity-context) · 个人维护

**为 AI 编码代理提供可审查、有出处的共享项目记忆基础设施**

运行在用户自有基础设施上的记忆与上下文服务：捕获决策、文档与项目知识，跨会话与多个编码代理共享；自动捕获生成待审建议，经人工审核后晋升为持久知识，检索结果带引用与来源溯源。核心回路为 capture → review → recall → update。后端以 Postgres 为规范状态，可选 Qdrant 与 Graphiti 索引辅助候选检索，结果进入上下文前校验作用域与可见性。提供安装器、pipx/SDK/CLI/本地 UI 及容器部署。当前处于 Alpha 阶段，API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记忆条目带引用与 provenance，检索结果以证据形式渲染
- 自动捕获产生待审建议，人工审核后才成为持久知识
- MCP server/Python/TypeScript SDK/HTTP API 多入口接入
- 支持多个编码代理共享同一记忆并按项目与线程隔离

## 适用场景

- 让新会话直接继承此前项目决策与证据，不必整段复制对话
- 团队多个编码代理共享同一份项目记忆
- 在自有基础设施上自托管团队知识库

## 场景标签

`Agent 记忆` `知识图谱` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Shared project memory for AI agents, with sources you can inspect and changes you can review.**
> L66: Use the HTTP API or an SDK to add memory to an application. Coding agents can
> L111: **Alpha, under active development.** APIs and deployment details may change.

## 星数曲线

```mermaid
xychart-beta
    title "777genius/infinity-context 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `417ac6784520` · [字段定义](../../DATASET.md)*
