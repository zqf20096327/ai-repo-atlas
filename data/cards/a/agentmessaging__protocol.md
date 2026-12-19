# agentmessaging/protocol

⭐ 43 · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/agentmessaging/protocol) · [官网](https://agentmessaging.org) · 组织维护

**AI agent 间安全通信的开放消息协议规范**

AMP 是一套联邦式消息协议规范，定义 AI agent 的地址格式、注册、签名消息信封与跨服务商路由，目标是让不同系统/服务商托管的 agent 能相互发现、认证并收发消息。安全机制包括 Ed25519 全量消息签名、信任注解防提示注入、重放保护与本地优先存储。以 16 份规范文档形式提供，附 curl 调用示例与 Claude Code 插件实现（含 amp-init 等 CLI 工具），协议本身由 23blocks 维护，Apache 2.0 许可。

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
- 联邦架构：跨服务商路由消息，无中心数据库
- 信任注解与提示注入模式附录用于防护注入攻击
- REST + WebSocket API，另有本地 mesh 网络与端到端加密等可选扩展

## 适用场景

- 多个开发 agent（前端/后端/数据库）按任务链协调工作
- CI/CD 流水线 agent 间通知构建、评审、测试与部署状态
- 企业内跨部门 agent 的带加密认证的消息传递

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The Open Standard for AI Agent Communication** - A federated protocol enabling AI agents to discover, authenticate
> L40: Agent Messaging Protocol (AMP) provides a standard way for AI agents to communicate with structured addresses:
> L177: Agent Messaging Protocol is currently maintained by 23blocks. The protocol specification is open source under Apac

## 星数曲线

```mermaid
xychart-beta
    title "agentmessaging/protocol 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-12-05", "2026-12-18", "2026-12-19"]
    y-axis "stars" 38 --> 44
    line [39, 40, 41, 42, 43, 43]
```

2026-11-20 39 → 2026-12-19 43（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `79fdd6a324bb` · [字段定义](../../DATASET.md)*
