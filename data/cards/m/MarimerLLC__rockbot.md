# MarimerLLC/rockbot

⭐ 40 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/MarimerLLC/rockbot) · 组织维护

**个人云原生自主 agent：让模型干活但接触不到凭证**

面向个人的自主 AI agent，通过 MCP 服务器读写邮件、日历、文件等服务，通过 A2A 与其他 agent 协作，支持定时任务、变更监听和操作前审批。架构上由小内核、持有全部凭证的 bridge 和隔离沙箱容器组成：模型不持有任何密钥，模型写的代码只在无外网沙箱中运行，审批门与预算以代码实现。以三个容器经 Docker Compose 或 Kubernetes 运行，通过 CLI 或 Blazor Web UI 交互，支持模型别名、重试、降级链与用量记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- bridge 集中持有全部密钥，agent 与沙箱均不接触凭证
- 模型写的代码只在无网络沙箱容器内执行，审批门与预算为代码边界
- 模型别名机制带重试、限流暂停、冷却与有序降级链
- MCP 与 A2A 双向集成，支持资源监听、长任务与向用户提问

## 适用场景

- 让 agent 24 小时处理我的邮件、日历和文件
- 定时运行自动化任务并在关键操作前人工审批
- 自托管 OpenAI 兼容模型配合 agent 使用

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: RockBot is a personal AI agent that works for you around the clock: it chats with you, reads
> L16: - **The model never holds a credential.** A bridge holds every key (model providers, MCP
> L22: - **Safety boundaries are code, not prompts:** the approval gate, budgets and the sandbox.

## 星数曲线

```mermaid
xychart-beta
    title "MarimerLLC/rockbot 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-25"]
    y-axis "stars" 37 --> 41
    line [38, 39, 40, 40]
```

2026-11-26 38 → 2026-12-25 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6858282a04d5` · [字段定义](../../DATASET.md)*
