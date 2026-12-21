# agentmessaging/protocol

⭐ 43 · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/agentmessaging/protocol) · [官网](https://agentmessaging.org) · 组织维护

**AI Agent 间安全通信的开放联邦协议标准**

AMP 是一个定义 AI agent 相互发现、认证与收发消息的协议规范，采用 user@tenant@provider 的结构化地址与联邦路由架构。安全机制包括 Ed25519 消息签名、发送方身份认证、针对提示注入的信任标注、重放防护、本地优先存储与无中心数据库设计。规范含 22 个分册（含端到端加密、注册码、入站策略等可选扩展），提供 REST + WebSocket API，由 23blocks 维护，Apache 2.0 许可，附 Claude Code 插件形式的 CLI 工具与参考实现。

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

- Ed25519 签名与规范化签名格式防止身份伪造
- 联邦架构支持跨 provider 路由，无中心数据库
- 信任标注与附录提示注入模式清单防御注入攻击
- 规范含可选扩展：HPKE 端到端加密、设备审批、租户入站策略

## 适用场景

- 多 agent 开发团队中前后端、数据库 agent 间委派任务
- CI/CD 流水线 agent 间通知与协调
- 跨部门业务 agent 的安全消息传递
- 协调者 agent 拆解研究子任务并分派给专家 agent

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The Open Standard for AI Agent Communication** - A federated protocol enabling AI agents to discover, authenticate
> L40: Agent Messaging Protocol (AMP) provides a standard way for AI agents to communicate with structured addresses:
> L59: |**Simple**|REST + WebSocket API, easy to implement|

## 星数曲线

```mermaid
xychart-beta
    title "agentmessaging/protocol 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-12-05", "2026-12-18", "2026-12-21"]
    y-axis "stars" 38 --> 44
    line [39, 40, 41, 42, 43, 43]
```

2026-11-22 39 → 2026-12-21 43（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d1590684f6fc` · [字段定义](../../DATASET.md)*
