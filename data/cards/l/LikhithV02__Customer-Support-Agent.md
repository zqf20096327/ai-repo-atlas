# LikhithV02/Customer-Support-Agent

⭐ 11 · Python · 推送 2026-12-27 · [GitHub](https://github.com/LikhithV02/Customer-Support-Agent) · [官网](https://likhithv02.github.io/Customer-Support-Agent/) · 个人维护

**面向电商客服的退款决策 AI Agent：LLM 提议、代码裁决**

一个处理电商退款的客服 Agent：登录客户在聊天界面提问，Agent 通过 LangGraph StateGraph 运行 ReAct 工具调用循环，查询订单、对照退款政策给出批准/拒绝/升级人工三种处置。核心机制是退款写入前由确定性政策引擎在工具内独立复检，LLM 无法直接决定退款。附带管理端控制台实时流式展示推理轨迹；验证体系包括 83 条黄金对话评估、120 次 red-team 攻击与 Locust 负载测试。通过 Docker Compose 一键启动，提供 demo 沙箱模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性政策引擎作为工具闸门：退款写入前独立复检，注入攻击不能越权退款
- LangGraph ReAct 循环 + 4 类退款工具（查档/资格检查/退款/升级）
- 推理事件持久化并经 Redis pub/sub + SSE 实时呈现于管理控制台
- Opik 黄金集评估、promptfoo red-team、Locust 负载测试随 PR 运行

## 适用场景

- 给电商客服系统接入受政策约束的退款自动化处理
- 研究 LLM Agent 的 prompt injection 防护与确定性闸门设计
- 作为含评估/red-team/负载测试完整验证链路的参考实现

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L10: An AI customer-support agent that **approves, denies or escalates e-commerce
> L12: checks it against the refund policy and acts. The LLM proposes, the code
> L113: The agent is a LangGraph `StateGraph` running a tool-calling **ReAct loop**: an

## 星数曲线

```mermaid
xychart-beta
    title "LikhithV02/Customer-Support-Agent 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-12-26", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-11-08 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `bde6dc78d7ae` · [字段定义](../../DATASET.md)*
