# verygoodplugins/automem

⭐ 840 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/verygoodplugins/automem) · [官网](https://automem.ai/) · 组织维护

**为 AI 助手提供跨会话长期记忆的图+向量存储服务**

AutoMem 是面向 AI 助手的长期记忆服务：以 FalkorDB 图数据库存储记忆节点及 11 种类型化关系，以 Qdrant 存储嵌入向量，召回时混合语义、关键词、元数据、图关系、时间与重要性等十个信号加权排序，检索过程不调用生成式 LLM。通过本地/远程 MCP 服务器与 REST API 接入 Claude Desktop、Cursor、ChatGPT 等客户端，可用 Docker Compose 本地运行或部署到 Railway。README 标注其处于 pre-1.0 阶段并列出标签过滤与时间更新等已知召回限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- FalkorDB 图 + Qdrant 向量双存储层，11 种可授权关系类型与 3 种自动边
- 召回不经生成式 LLM 调用，混合十信号加权排序
- 支持多跳桥接发现（bridge discovery）与受神经科学启发的记忆固化周期
- 同时暴露 MCP（本地/远程）与 REST API，支持本地 Docker 或 Railway 部署

## 适用场景

- 让编码/聊天助手跨会话记住决策、偏好与上下文
- 在多个 AI 工具间共享同一份记忆数据
- 自托管部署以掌控记忆数据与配置

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Long-term memory for AI assistants — fast, private, and yours.
> L26: **One memory across your tools.** Use the local MCP server with Claude Desktop, Cursor, Claude Code, Codex, Copilot
> L53: AutoMem combines two storage layers behind a single API:

## 星数曲线

```mermaid
xychart-beta
    title "verygoodplugins/automem 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-30", "2026-12-31"]
    y-axis "stars" 830 --> 841
    line [831, 832, 834, 835, 836, 838, 839, 840]
```

2026-12-02 831 → 2026-12-31 840（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `49fa5ce20de7` · [字段定义](../../DATASET.md)*
