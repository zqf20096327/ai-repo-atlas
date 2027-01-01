# CodeSoul-co/Plasmod

⭐ 39 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/CodeSoul-co/Plasmod) · [官网](https://plasmod.code-soul.com/) · 组织维护

**面向 AI Agent 的原生数据库：记忆、状态与结构化证据检索**

用 Go 编写、提供 Python SDK（pyplasmod）的开源 agent-native 数据库，为 AI 应用与多智能体系统提供记忆与检索基础设施。将 event、memory、state、artifact、edge 建模为一等数据库对象，写入经 append-only WAL，支持事件驱动的状态演化、带溯源与证明轨迹的结构化证据检索、workspace/session 多租户隔离及冷热分层存储。通过 Docker 单命令部署，集成 LangChain 适配器，嵌入默认用 TF-IDF，也可选 OpenAI/Cohere/ONNX 等。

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

- Event/Memory/State/Artifact/Edge 一等对象模型
- Append-only WAL 支持审计、回放与时间点查询
- 查询返回含溯源、证明轨迹与图上下文的证据包
- workspace/session 多租户隔离与热/温/冷分层存储

## 适用场景

- 为 RAG 系统返回带来源归属和置信度的检索结果
- 给自治 Agent 维护跨会话的长期记忆
- 多智能体协作时做工作区隔离与冲突检测
- 构建可解释的决策支持系统需要证据链

## 场景标签

`Agent 记忆` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L16: Plasmod is an open-source **agent-native database** designed for AI applications and multi-agent systems. It provid
> L24: Written in Go with a Python SDK (`pyplasmod`), Plasmod can be deployed via Docker for local development or scaled f

## 星数曲线

```mermaid
xychart-beta
    title "CodeSoul-co/Plasmod 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-15", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 25 --> 40
    line [26, 27, 28, 29, 31, 32, 34, 33, 35, 39, 39]
```

2026-12-02 26 → 2027-01-01 39（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d193f7728400` · [字段定义](../../DATASET.md)*
