# agentmessaging/protocol

⭐ 43 · JavaScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/agentmessaging/protocol) · [官网](https://agentmessaging.org) · 组织维护

**供 AI agent 之间安全发现、认证与通信的开放协议**

AMP 定义 AI agent 互相发现、认证与发消息的开放协议规范：结构化地址（agent@tenant.provider）支持跨 provider 联邦路由；每条消息以 Ed25519 签名验证发送方身份，外部消息带信任注解防提示注入，本地优先存储、无中心数据库。接口为 REST + WebSocket，规范含 22 个文档与多个可选扩展（E2EE、消息状态、平台 API 等）。规范以 Apache 2.0 开源，由 23blocks 维护；实现包括参考实现 AI Maestro、Claude Code 插件与商业托管服务 CrabMail。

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

- Ed25519 消息签名与发送方认证、重放保护
- 结构化地址跨 provider 联邦路由
- REST + WebSocket API，22 个规范文档与可选扩展
- 信任注解防提示注入（附录 A 提供模式清单）

## 适用场景

- 多 agent 开发团队之间任务委派与协作
- CI/CD 流水线 agent 相互通知构建、测试、部署状态
- 企业内跨部门 agent 带加密签名的安全通信

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The Open Standard for AI Agent Communication** - A federated protocol enabling AI agents to discover, authenticate
> L40: Agent Messaging Protocol (AMP) provides a standard way for AI agents to communicate with structured addresses:
> L56: |**Federated**|Multiple providers can interoperate and route messages cross-provider|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b188ee18cd3e` · [字段定义](../../DATASET.md)*
