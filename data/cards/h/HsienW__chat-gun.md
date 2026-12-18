# HsienW/chat-gun

⭐ 141 · TypeScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/HsienW/chat-gun) · 个人维护 · 中文 README

**全端 AI Agent 应用：售后客服示例带引用 RAG 与人工核准**

由 Frontend、BFF 与 LangGraph Runtime 组成的全端 Agent 应用，分为两层：底层 Agent 平台负责工具统一调度、检索答案回溯、外部状态变更需人工核准与幂等键保证；上层业务场景包括 Gun Chat 对话/深度研究与 Gun Shop 售后客服链路（意图分流→商品卡片→政策问答→退款申请→人工核准→幂等执行）。检索基于 PostgreSQL + pgvector，配 rerank 与证据门槛，无依据时拒答；提供 OpenTelemetry/Opik 观测与两层评测。业务语料与订单工具为模拟数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个 Graph 共用同一 Runtime（Deep Researcher、Chat Assistant、Shopping Assistant、Math Solver、MCP Agent）
- 副作用治理：外部状态变更先经持久化人工核准，幂等键使重复送出只生效一次
- PostgreSQL + pgvector 检索配 qwen3-rerank 与证据门槛，无依据明确拒答
- 提供 Metrics、OpenTelemetry 与 Opik tracing 及 deterministic/live 两层评测

## 适用场景

- 搭建需要人工核准外部操作（如退款）的客服 Agent
- 参考带引用、可拒答的 RAG 检索管线实现
- 了解 Agent 副作用幂等与状态可观测的工程做法

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L34: Chat Gun 是一套由 Frontend、BFF 與 LangGraph Runtime 組成的全端 Agent 應用。
> L36: - AI 業務場景：是上層功能，建立在平台能力之上，目前有兩個入口 **Gun Chat** 處理一般對話與深度研究，**Gun Shop** 是一條從商品查詢、政策問答到退款核准的 AI 智能客服鏈路。

## 星数曲线

```mermaid
xychart-beta
    title "HsienW/chat-gun 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 140 --> 142
    line [141, 141]
```

2026-11-19 141 → 2026-12-18 141（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `45eb6e04d94d` · [字段定义](../../DATASET.md)*
