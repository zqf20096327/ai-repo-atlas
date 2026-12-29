# ClaudioDrews/memory-os

⭐ 1,453 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ClaudioDrews/memory-os) · 个人维护

**为 Hermes Agent 提供七层持久记忆的本地系统**

Memory OS 是面向 Hermes Agent 的记忆基础设施：以 Qdrant 存储向量数据，维护结构化事实（带信任评分）、Fabric 条目、自动策展 wiki 与会话历史索引，按相关性门控在每轮对话前注入上下文。通过 setup.sh 在 Ubuntu 安装，worker 每 10 分钟索引 Hermes 会话，定时执行衰减扫描。限制：每次索引的对话消耗一次嵌入调用（本地免费、OpenRouter 计费），一次会话不会自动提取事实，部分阈值余量较窄。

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

- 七层记忆架构：事实、Fabric、wiki、会话索引与上下文注入
- 所有来源设相关性门控，Qdrant 或嵌入端点宕机时回退词法检索
- 每周衰减扫描与归档，人工创建的 vault 内容不自动删除
- 本地嵌入模型支持 qwen3-embedding:0.6b，不依赖特定 LLM provider

## 适用场景

- 让 Hermes Agent 跨会话记住项目与决策
- 在本地自托管 agent 的长期记忆
- 以语义搜索召回措辞不同的历史对话

## 场景标签

`Agent 记忆` `RAG` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L10: Memory OS turns Hermes Agent into a real long-term collaborator — one that remembers your projects, your decisions,
> L12: **Memory infrastructure runs entirely on your machine. Works with any LLM provider — OpenRouter, OpenAI, Anthropic,

## 星数曲线

```mermaid
xychart-beta
    title "ClaudioDrews/memory-os 星数(近 17 点)"
    x-axis ["2026-11-30", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 1393 --> 1458
    line [1398, 1399, 1431, 1432, 1434, 1435, 1437, 1440, 1442, 1443, 1446, 1447, 1446, 1449, 1452, 1453, 1453]
```

2026-11-30 1,398 → 2026-12-29 1,453（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `afaa8329aa01` · [字段定义](../../DATASET.md)*
