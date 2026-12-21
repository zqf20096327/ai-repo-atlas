# FrancescoCaracciolo/CharacterMemory

⭐ 28 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/FrancescoCaracciolo/CharacterMemory) · 个人维护

**给 LLM 角色提供类人记忆管理的 Python 库与 MCP 服务器**

CharacterMemory 为 AI 角色提供持久化记忆层：内置事实、情节、情绪、世界状态、日历、用户摘要等 10 类可开关的记忆系统，检索结合嵌入相似度与 BM25 词法搜索，并计入情绪强度、时间与地点因素；每 5-10 轮触发 LLM 抽取与去重流程，另提供知识图谱检索（Self/Person/Episode/Fact/Location/Entity 节点）。以 pip 库、FastAPI 服务器（WebUI + MCP 端点 + HTTP API）形式交付，聊天与嵌入模型通过任意 OpenAI 兼容 /v1 端点配置。README 未列最低硬件要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 类可开关的记忆系统（事实、情节、情绪、世界、日历等）
- 检索结合 Embedding 相似度 + BM25，并计入情绪、近期性与地点
- 每 5-10 轮触发 LLM 记忆抽取与冲突去重流程
- 提供 MCP 服务器端点，可接入 Claude Desktop、Cursor 等客户端

## 适用场景

- 为角色扮演/陪伴类 AI 应用添加长期记忆
- 通过 MCP 把记忆读写工具接入 Agent
- 构建需要情感联结与世界观一致性的 AI 角色

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L69: **Character Memory is both a library for developers and a ready-to-integrate tool for third party applications**
> L72: - MCP server, to integrate tools to read and edit memory into Agents

## 星数曲线

```mermaid
xychart-beta
    title "FrancescoCaracciolo/CharacterMemory 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-22 28 → 2026-12-21 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8f2b284875c0` · [字段定义](../../DATASET.md)*
