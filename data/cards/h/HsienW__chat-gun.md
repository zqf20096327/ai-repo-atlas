# HsienW/chat-gun

⭐ 141 · TypeScript · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/HsienW/chat-gun) · 个人维护 · 中文 README

**全栈 AI Agent 应用：客服/对话/研究链路，人工核准副作用**

由 Frontend、BFF 与 LangGraph Runtime 组成的全端 Agent 应用，含五个共用 Runtime 的 Graph（Deep Researcher、Chat Assistant、Shopping Assistant、Math Solver、MCP Agent）。关键机制：改变外部状态的工具须先经人工核准、业务操作幂等键保证重复提交只生效一次、检索经 rerank 与证据门槛并绑定引用、无依据时明确拒答。提供 Gun Chat 与 Gun Shop 两个入口，订单工具为模拟，仅面向本地开发。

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

- 五个 Graph 共用同一套 LangGraph Runtime（流式输出、可中途取消）
- HITL 人工核准 + 幂等键 + side-effect ledger，退款类操作只生效一次
- PostgreSQL + pgvector 检索，qwen3-rerank 与证据门槛，无依据明确拒答
- OpenTelemetry 与 Opik tracing，附 Recall@5/MRR 等离线评测工具

## 适用场景

- 搭建带引用与拒答机制的售后客服 AI 链路
- 演示工具调用副作用需人工核准的 Agent 流程
- 本机运行多步研究、对话与数学求解等 Agent 场景
- 参考 BFF/state 防护的可信边界设计

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L34: Chat Gun 是一套由 Frontend、BFF 與 LangGraph Runtime 組成的全端 Agent 應用。
> L36: - AI 業務場景：是上層功能，建立在平台能力之上，目前有兩個入口 **Gun Chat** 處理一般對話與深度研究，**Gun Shop** 是一條從商品查詢、政策問答到退款核准的 AI 智能客服鏈路。
> L64: - **Model providers**：支援 Qwen、OpenAI-compatible 與 CC-compatible endpoints，由 LLM Gateway 統一處理模型能力檢查與呼叫。

## 星数曲线

```mermaid
xychart-beta
    title "HsienW/chat-gun 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 140 --> 142
    line [141, 141]
```

2026-12-02 141 → 2027-01-01 141（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `9cffbd4a153b` · [字段定义](../../DATASET.md)*
