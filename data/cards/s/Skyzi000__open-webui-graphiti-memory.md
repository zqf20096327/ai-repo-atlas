# Skyzi000/open-webui-graphiti-memory

⭐ 32 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Skyzi000/open-webui-graphiti-memory) · 个人维护

**为 Open WebUI 提供基于 Graphiti 的时序知识图谱记忆扩展**

一组运行在 Open WebUI 内部的扩展，包含 Filter、Action 和 Tools 三类组件：Filter 在每轮对话前自动检索相关记忆并注入 LLM 上下文，对话后自动抽取新信息存入 Graphiti 知识图谱；Action 按钮用于手动保存指定消息；Tools 提供 AI 可调用的记忆管理与只读检索功能。依赖 Python 3.10+、Neo4j 图数据库与支持 JSON 结构化输出的 OpenAI 兼容 LLM 端点，支持多用户记忆隔离、Redis 分布式部署和内置记忆迁移。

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

- 时序知识图谱记忆：记录信息有效时间，支持历史查询
- Filter 自动检索注入 + 对话后自动抽取存储，多用户记忆隔离
- AI 可调用的记忆管理与只读搜索工具，含删除确认机制
- 支持 Open WebUI 内置记忆到 Graphiti 的幂等迁移

## 适用场景

- 给 Open WebUI 对话加上跨会话的长期记忆
- 团队共享知识库并区分只读/可写 AI 权限
- 把现有内置记忆迁移到知识图谱结构化管理

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L7: This extension provides **temporal knowledge graph-based memory** for Open WebUI, powered by Graphiti. The core impl
> L26: 1. **Before LLM Processing**: Automatically searches for relevant memories based on the current conversation
> L130: - Open WebUI

## 星数曲线

```mermaid
xychart-beta
    title "Skyzi000/open-webui-graphiti-memory 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-13", "2026-12-26"]
    y-axis "stars" 29 --> 33
    line [30, 32, 32]
```

2026-11-27 30 → 2026-12-26 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `0a0e7865afc0` · [字段定义](../../DATASET.md)*
