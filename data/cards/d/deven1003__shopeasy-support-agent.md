# deven1003/shopeasy-support-agent

⭐ 10 · 推送 2026-10-04 · [GitHub](https://github.com/deven1003/shopeasy-support-agent) · 个人维护

**基于 LangGraph+Claude 的电商客服 Agent 展示项目**

面向电商客服场景的 agentic AI 助手展示仓库：从真实订单数据与公司政策文档（RAG）回答问题，按业务规则处理退款，超过 Rs 500 的退款通过 LangGraph interrupt() 暂停整个图等待人工审批，会话状态存 SQLite 可跨重启恢复。架构上用 Haiku 做分类与摘要、Sonnet 做推理与工具调用，嵌入采用本地 FastEmbed（bge-small）并提供 BM25 回退。注意：仓库仅作展示，源代码保持私有，无安装说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 退款超阈值时 interrupt() 暂停图并等人工审批，SqliteSaver 支持重启后恢复
- 本地嵌入 RAG（FastEmbed bge-small）带 BM25 关键词回退
- 退款规则（退货窗口、归属、重复退款、审批阈值）在 Python 代码中强制执行
- 模型按成本路由：Haiku 分类/摘要，Sonnet 推理，跑题回复零模型调用

## 适用场景

- 客服团队演示退款审批人工介入流程
- 参考 LangGraph human-in-the-loop 与检查点机制的展示案例
- 了解客服 Agent 的防提示注入与确定性测试设计

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: **An agentic AI customer support assistant built with LangGraph, LangChain and Claude**
> L5: It answers from real order data and company policies, processes refunds under business rules,

## 星数曲线

```mermaid
xychart-beta
    title "deven1003/shopeasy-support-agent 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-12-03", "2026-12-10"]
    y-axis "stars" 7 --> 11
    line [8, 9, 10, 10]
```

2026-11-12 8 → 2026-12-10 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `88df7c65547c` · [字段定义](../../DATASET.md)*
