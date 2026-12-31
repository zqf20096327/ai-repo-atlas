# jmm2020/engram-cortex

⭐ 3 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jmm2020/engram-cortex) · 个人维护

**为 AI agent 提供图谱化长期记忆的 MCP 服务器**

基于 Memgraph 图数据库构建的 agent 记忆系统：记忆以 engram 节点存储（内容、类型、重要性、嵌入、foresight 条件），通过类型化突触（因果链、语义相似、实体提及）连接；召回采用 BM25+向量混合融合及基于 BM25 种子沿因果边游走的关联通道。边具有 Hebbian 可塑性，参与成功召回的边增强、未用边衰减。全部通过 stdio MCP 服务器（14 个工具）提供，支持 Docker Compose 本地运行，Kafka 事件扇出可选且默认关闭。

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

- BM25 + 向量 + 关联通道的混合召回，带游走来源证明
- 类型化突触（CAUSED_BY/RESOLVED_BY/SUPERSEDES）多跳因果遍历
- Hebbian 可塑性与按召回率的使用生命周期管理
- 提供 embedding LoRA 微调配方与自监督可答性评估流水线

## 适用场景

- 为多 agent 系统提供通过 MCP 共享的长期记忆层
- 需要因果链追溯的事件/事故知识库问答
- 按使用率审查与修剪记忆、防止记忆无限膨胀

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L10: engram-cortex is a memory system for AI agents built on a graph database
> L20: Everything is served over a stdio **MCP server** (14 tools), and the whole
> L65: is the memory layer you can plug into any of them via MCP. See

## 星数曲线

```mermaid
xychart-beta
    title "jmm2020/engram-cortex 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `978eb09404d0` · [字段定义](../../DATASET.md)*
