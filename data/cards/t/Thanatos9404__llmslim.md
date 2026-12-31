# Thanatos9404/llmslim

⭐ 32 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Thanatos9404/llmslim) · [官网](https://www.llmslim.app) · 个人维护

**无 LLM 调用的 agent 长期记忆与上下文压缩 MCP 服务器**

LLMSlim 逐字存储用户与 agent 的消息到 SQLite/Postgres/MongoDB，召回时用确定性排序代码在 token 预算内返回相关片段，全程不做模型调用、无需 API key。提供五种 MCP 工具，可作为 MCP 服务器、Python 库或 HTTP 服务器运行；另含 LLMSlim Core 的抽取式提示压缩与自适应上下文规划器。服务器启动时固定用户与 agent id，防止注入文本跨用户读写。召回默认词法匹配，语义模式需安装可选 cross-encoder。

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

- 逐字存储、确定性召回，无 LLM/嵌入模型/API key
- 五个 MCP 工具：remember/recall/list_memories/forget/fit_context
- 抽取式提示压缩与 Adaptive Context Planner（token 预算内规划上下文）
- 支持 SQLite/Postgres/MongoDB 后端与 Python/TypeScript 双 SDK

## 适用场景

- 给 Claude Code 等 MCP 客户端加跨会话长期记忆
- 把长日志或检索文档压缩进 token 预算以降低成本
- 为多用户 agent 系统隔离存储各自的记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Long-term memory and context selection for AI agents and coding tools, with no LLM call.**
> L87: - **Makes no LLM call.** By default, storing and recalling are plain code: no model, no embedding API, no API key.
> L151: |What it is|The open-source library, MCP server and HTTP server|The hosted edition, run by us|The self-hosted edit

## 星数曲线

```mermaid
xychart-beta
    title "Thanatos9404/llmslim 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 26 --> 33
    line [27, 28, 32, 32]
```

2026-12-02 27 → 2026-12-31 32（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `0f8820a39092` · [字段定义](../../DATASET.md)*
