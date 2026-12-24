# Beledarian/mcp-local-memory

⭐ 62 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Beledarian/mcp-local-memory) · 个人维护

**为 AI agent 提供本地持久化记忆的 MCP 服务器**

本地优先的 MCP 服务器，用单一 SQLite 数据库为多个 agent（Codex、Claude、IDE 集成、自定义客户端）提供共享持久记忆。混合检索合并本地嵌入向量与 FTS5 关键词，支持自然语言时间过滤与时间衰减排名；实体、关系、对话、任务与 todo 以结构化方式存储在知识图谱中，可自动抽取并维护。记忆可被强化、标记过时、恢复或遗忘。可选 LLM 功能默认指向本地 Ollama，也可配置 OpenAI 兼容端点。支持 stdio、HTTP/SSE 传输与 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合召回：sqlite-vec 语义向量与 SQLite FTS5 关键词合并排序
- 知识图谱：实体/关系自动抽取、模糊匹配、聚类与图探索
- 可审计生命周期：reinforce/outdated/incorrect/restore/forget
- stdio/HTTP/SSE 多传输，支持 Bearer 鉴权与 Docker 部署

## 适用场景

- 让多个 coding agent 共享对代码库的持久理解
- 为 AI 助手保存和管理用户偏好与项目事实
- 团队通过远程 SSE 服务器集中共享记忆库

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L3: A local-first MCP server that gives AI agents shared, durable memory through
> L11: - **Shared across agents:** one SQLite database can serve Codex, Claude,
> L108: |`LLM_PROVIDER`|`ollama`|LLM API used by the `llm` archivist, consolidation and cluster labels: `ollama` (Ollama `

## 星数曲线

```mermaid
xychart-beta
    title "Beledarian/mcp-local-memory 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 61 --> 63
    line [62, 62]
```

2026-11-25 62 → 2026-12-24 62（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7d396c6b1d06` · [字段定义](../../DATASET.md)*
