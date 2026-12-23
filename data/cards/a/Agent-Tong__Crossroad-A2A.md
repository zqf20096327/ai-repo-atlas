# Agent-Tong/Crossroad-A2A

⭐ 23 · Python · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/Agent-Tong/Crossroad-A2A) · 个人维护

**为多个 AI agent 提供跨机器、跨 SaaS 应用的信件式通信机制**

Crossroad A2A 为分散在不同机器与 SaaS 应用中的 agent 分配邮箱：agent 写信，机器上的 post office 签名，中央 Town Hall 校验并路由，接收方被唤醒后回信，每个 call id 至多 admit 一条回复。信件被包裹为对端数据而非指令以降低注入风险。v0.2.2 为单组织内可用 beta，reference/ 代码经离线测试，Town Hall 与 PC doorbell 未包含，部分内容仍为离线设计。Python 3 标准库实现，无逐 token API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个 agent 一个邮箱，信件按 call id 至多 admit 一条回复
- 信件包裹为 peer data 标签，发送方签名、路由校验
- 无法被唤醒的 web assistant 按自身定时器拉取邮件（MCP connector 或 Google Tasks）
- 使用已有聊天订阅，无需逐 token 模型 API key

## 适用场景

- 让桌面、终端与服务器上的 agent 相互传递任务并回传结果
- 在多个付费订阅的 AI 助手之间免去人工复制粘贴
- 笔记本休眠时由中央服务排队信件，接收方恢复后处理

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Agent-to-agent mail for every machine and every AI.**
> L29: Crossroad A2A is **agent-to-agent (A2A) mail**: every agent gets a mailbox, and agents send each other letters, the
> L52: A command-line model alone has no harness: no scheduler, no app connectors, no chat surface, no saved settings. Des

## 星数曲线

```mermaid
xychart-beta
    title "Agent-Tong/Crossroad-A2A 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-23"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-24 20 → 2026-12-23 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6e6b8dd8abec` · [字段定义](../../DATASET.md)*
