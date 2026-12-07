# agentmessaging/protocol

⭐ 42 · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/agentmessaging/protocol) · [官网](https://agentmessaging.org) · 组织维护

**AI agent 跨系统安全互发消息的开放联邦协议标准**

AMP 是一套针对 AI agent 间通信的开放协议规范（Apache 2.0）：以 `agent@tenant.provider` 结构化地址让不同系统上的 agent 相互发现、认证并传递消息。机制包括 Ed25519 每消息签名、发件方身份认证、外部消息信任注解防提示注入、消息 ID 与时间戳防重放、本地优先存储与联邦架构（无中心数据库）。README 给出 REST/WebSocket API 示例、13 份规范文档、CLI 工具与一个 Claude Code Skill 实现；已列出部分 provider 端点状态为 Coming Soon。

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

- Ed25519 签名与规范化签名格式防止身份冒用
- 外部消息信任注解用于提示注入防御
- 联邦架构支持跨 provider 路由消息
- 提供 REST + WebSocket API 与 Claude Code Skill 形式的 CLI 工具

## 适用场景

- 多 agent 开发团队中前端、后端、数据库 agent 相互委托任务
- CI/CD 流水线中构建、测试、部署 agent 之间互发通知
- 企业内跨部门 agent 以加密签名方式安全通信

## 场景标签

 · 领域:AI agent 基础设施/通信协议

## 证据(README 行号)

> L3: **The Open Standard for AI Agent Communication** - A federated protocol enabling AI agents to discover, authenticate
> L40: Agent Messaging Protocol (AMP) provides a standard way for AI agents to communicate with structured addresses:
> L59: |**Simple**|REST + WebSocket API, easy to implement|

## 星数曲线

```mermaid
xychart-beta
    title "agentmessaging/protocol 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-18", "2026-11-23", "2026-11-25", "2026-12-05", "2026-12-07"]
    y-axis "stars" 35 --> 43
    line [36, 38, 39, 40, 41, 42, 42]
```

2026-11-07 36 → 2026-12-07 42（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5c1f906a4174` · [字段定义](../../DATASET.md)*
