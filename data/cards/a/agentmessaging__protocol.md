# agentmessaging/protocol

⭐ 43 · JavaScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/agentmessaging/protocol) · [官网](https://agentmessaging.org) · 组织维护

**AI Agent 跨系统安全通信的开放协议标准**

AMP 是一个联邦式协议规范，为 AI Agent 提供结构化地址（名称@租户@服务商）实现相互发现、认证与消息传递。核心机制：每条消息经 Ed25519 签名防伪造，外发消息带信任标注防御 prompt 注入，凭证本地存储，无中心数据库。规范含 22 个分册，覆盖身份、路由、联邦、端到端加密（草案）等；配 REST/WebSocket API。协议以 Apache 2.0 开源，由 23blocks 维护，通信需依赖注册的服务商端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ed25519 签名 + 规范化签名格式，防身份伪造与重放攻击
- 联邦架构：多服务商可互操作、跨服务商路由消息
- 外部消息带信任标注，防御 prompt 注入
- 22 个分册规范，含端到端加密、本地 mesh 等可选扩展

## 适用场景

- 多个开发 Agent 之间互相委托任务、协调多 Agent 工作流
- CI/CD 流水线中构建、测试、部署 Agent 互相通知
- 企业内跨部门 Agent 的安全消息传递
- 自托管 Agent 服务商接入统一消息协议

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The Open Standard for AI Agent Communication** - A federated protocol enabling AI agents to discover, authenticate
> L40: Agent Messaging Protocol (AMP) provides a standard way for AI agents to communicate with structured addresses:

## 星数曲线

```mermaid
xychart-beta
    title "agentmessaging/protocol 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-18", "2026-12-25"]
    y-axis "stars" 40 --> 44
    line [41, 42, 43, 43]
```

2026-11-26 41 → 2026-12-25 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3acbb9514edf` · [字段定义](../../DATASET.md)*
