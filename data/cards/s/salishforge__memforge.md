# salishforge/memforge

⭐ 15 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/salishforge/memforge) · [官网](https://github.com/salishforge/memforge#readme) · 个人维护

**为 AI agent 提供睡眠周期式记忆管理服务**

受神经科学启发的 agent 记忆系统，以 TypeScript 实现并依赖 PostgreSQL。记忆分热/温/冷三层存储，支持关键词+向量混合检索、知识图谱、LLM 驱动的反思与记忆改写；空闲期运行 10 阶段"睡眠周期"后台任务，对低置信度记忆做修正、合并与压缩。提供 HTTP API、MCP Server（30 个工具）、TypeScript/Python SDK 与 Docker 镜像。注意：项目已于 2026-11-16 声明弃用，停止维护；此前的 LongMemEval 基准数字已撤回。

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

- 三层记忆架构（热/温/冷）与关键词+语义混合检索（PostgreSQL FTS + pgvector）
- 10 阶段睡眠周期后台任务：冲突消解、记忆改写、反思与图谱维护
- MCP Server 提供 30 个工具，适配 Claude Code、Cursor 等 MCP 客户端
- Docker 单容器内置 PostgreSQL，零外部依赖启动

## 适用场景

- 为多 agent 系统提供跨会话的持久记忆存储与检索
- 利用空闲期睡眠周期自动整理、修正与压缩 agent 记忆
- 通过 MCP 把记忆能力接入 Claude Desktop / Claude Code 工作流

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L19: Neuroscience-inspired memory system for AI agents. Sleep cycles consolidate, revise, and strengthen memories — just
> L21: MemForge manages agent memory across three tiers (hot → warm → cold) with vector search, a knowledge graph, LLM-dri
> L70: - **MCP Server** — 30 tools for Claude Code, Cursor, and MCP-compatible AI tools

## 星数曲线

```mermaid
xychart-beta
    title "salishforge/memforge 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `797356bef116` · [字段定义](../../DATASET.md)*
