# negativexq/agentic-customer-service-platform

⭐ 13 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/negativexq/agentic-customer-service-platform) · [官网](https://omerfkoc.dev/projects/agentic-customer-service-platform) · 个人维护

**面向客服运营的 Agentic AI 平台：LLM 提议、确定性控制面执行**

以 LangGraph 工作流为核心的客服运营平台参考实现，覆盖订单查询、退款、取消、工单创建与人工转接。关键机制是权限边界：LLM 仅输出语义提议，认证、范围解析、策略、确认、重验证、幂等与执行均由服务端确定性代码控制；RAG 使用混合检索与 grounding 校验，证据不授予权限。附带 AgentOps 运营台（监控、接管、审计、知识编辑），README 给出以 Docker 为主的本地部署路径，并声明当前证据状态为 READY WITH WARNINGS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 仅生成语义提议，执行权威由确定性控制面持有
- LangGraph 有状态工作流：确认边界、挂起恢复、幂等防重复
- 混合 dense/BM25 检索与 grounding 校验，证据不足时拒答
- AgentOps 运营台：接管会话、逐 run 审计、版本化知识/指引管理

## 适用场景

- 搭建有退款/取消等敏感操作的客服助手并保留人工确认
- 需要审计每条 AI 决策从提议到执行的客服团队
- 作为 LLM 权限边界设计的参考实现来研究部署

## 场景标签

`LLM 可观测性` `RAG` · 领域:评测与运维

## 证据(README 行号)

> L5: **A production-oriented Agentic AI Control Plane for reliable customer-support workflows.**
> L7: This reference implementation answers knowledge questions and performs controlled actions such as order lookup, refu
> L9: Unlike a typical tool-calling chatbot, the LLM never receives direct mutation authority. It produces a semantic prop

## 星数曲线

```mermaid
xychart-beta
    title "negativexq/agentic-customer-service-platform 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-24", "2027-01-02"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-04 12 → 2027-01-02 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `e06a759c46c0` · [字段定义](../../DATASET.md)*
