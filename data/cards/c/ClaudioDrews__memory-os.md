# ClaudioDrews/memory-os

⭐ 1,458 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ClaudioDrews/memory-os) · 个人维护

**给 Hermes Agent 提供 7 层持久记忆的本地记忆系统**

为 Hermes Agent 附加的本地记忆基础设施：以 Qdrant 向量库与 Redis 为存储，提供七层记忆结构——结构化事实（带信任评分）、Fabric 条目、自动索引的会话历史、自策展 wiki 与衰减扫描等；每个会话注入经相关性门控筛选的上下文。每 10 分钟将 Hermes 会话索引进 Qdrant，密钥在入库前脱敏。通过 setup.sh 在 Ubuntu 上安装，记忆层全部运行在用户本机，支持 OpenRouter、OpenAI、Anthropic、Ollama 或本地模型作为 LLM 提供方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七层记忆结构：结构化事实（信任评分）、Fabric、会话索引、自策展 wiki 等
- 每 10 分钟将 Hermes 会话历史索引到 Qdrant，支持语义检索过往对话
- 所有记忆源带相关性门控，Qdrant 或嵌入端点不可用时回退词法检索
- 记忆基础设施本地运行，LLM 提供方无关

## 适用场景

- 让 Hermes Agent 在多会话间记住项目决策与推理过程
- 用语义检索找回措辞不同的历史对话
- 本地自托管场景下避免记忆订阅与供应商锁定

## 场景标签

`RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Memory OS — Hermes Agent Memory Operating System
> L10: Memory OS turns Hermes Agent into a real long-term collaborator — one that remembers your projects, your decisions,
> L12: **Memory infrastructure runs entirely on your machine. Works with any LLM provider — OpenRouter, OpenAI, Anthropic,

## 星数曲线

```mermaid
xychart-beta
    title "ClaudioDrews/memory-os 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1392 --> 1464
    line [1398, 1399, 1431, 1432, 1434, 1435, 1437, 1440, 1442, 1443, 1446, 1447, 1446, 1449, 1452, 1453, 1456, 1458, 1458]
```

2026-12-03 1,398 → 2027-01-02 1,458（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `baff02251290` · [字段定义](../../DATASET.md)*
