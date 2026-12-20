# MarimerLLC/rockbot

⭐ 40 · C# · MIT · 推送 2026-12-19 · [GitHub](https://github.com/MarimerLLC/rockbot) · 组织维护

**面向个人的自主云原生 AI 代理：安全地代管邮件、日历与文件**

RockBot 是一个全天候运行的个人 AI 代理：通过 MCP 服务器读写邮件、日历、文件等服务，通过 A2A 与其他代理协作，支持定时任务与变更监听，重要操作前需用户批准。架构上由小内核、持有全部凭证的 bridge 与模型代码仅在其中执行的沙箱容器组成，以 Docker Compose 或 Kubernetes 运行，支持 Anthropic 模型与任意 OpenAI 兼容端点的自托管模型。v2 取代了基于 RabbitMQ 的 v1（保留在 rockbot-v1 分支，以 NuGet 包发布）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 凭证与模型隔离：bridge 持有全部密钥，模型不接触凭证
- 模型生成代码仅在无外网沙箱容器中运行
- 以 MCP 与 A2A 为双向集成面，支持回调、长任务与用户提问
- 安全边界以代码实现：批准门、预算与沙箱

## 适用场景

- 让代理自动读写邮件、日历与文件并执行定时任务
- 通过 MCP 服务器接入自己的邮件/OneDrive 等服务
- 与团队其他代理（A2A/MCP）互相调用协作

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: RockBot is a personal AI agent that works for you around the clock: it chats with you, reads
> L14: It is built so that a capable model can do real work without being trusted with your secrets:
> L24: The agent itself is small: a kernel (durable inbox, a serializer per session, one model loop), a
> L26: reads and writes. It runs as a handful of containers with Docker Compose or on Kubernetes, and

## 星数曲线

```mermaid
xychart-beta
    title "MarimerLLC/rockbot 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-27", "2026-11-29", "2026-12-20"]
    y-axis "stars" 37 --> 41
    line [38, 39, 40, 40]
```

2026-11-21 38 → 2026-12-20 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c5e0322a3e72` · [字段定义](../../DATASET.md)*
