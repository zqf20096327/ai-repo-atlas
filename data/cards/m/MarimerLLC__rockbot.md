# MarimerLLC/rockbot

⭐ 40 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/MarimerLLC/rockbot) · 组织维护

**个人云端自主 AI agent：代管邮件日历文件，密钥隔离**

面向个人的自主 AI agent，通过 MCP 服务器读写邮件、日历、文件等服务，支持 A2A 与其他 agent 协作、定时任务、变更监视和重要操作的审批门。架构上将模型凭据集中在 bridge 容器，模型生成的代码只在没有外网的 sandbox 容器中运行，安全边界以代码实现。由 kernel、bridge、sandbox 等容器组成，用 Docker Compose 或 Kubernetes 部署，提供 CLI 和 Blazor Web UI 两种客户端。适用于希望 agent 全天候代办事务但不交出密钥的个人用户。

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

- bridge 集中持有全部密钥，模型本身不接触凭据
- 模型生成代码仅在无外网的 sandbox 容器中运行
- 审批门、预算与沙盒以代码形式实现安全边界
- 支持云端模型（Anthropic）与任意 OpenAI 兼容自托管端点，含模型别名、重试与 fallback 链

## 适用场景

- 让 agent 全天候读写邮件、日历与文件并执行定时任务
- 在密钥不出 bridge 的前提下让模型执行真实工作
- 通过 CLI 或 Web UI 与 agent 对话、审批操作和管理日程

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: RockBot is a personal AI agent that works for you around the clock: it chats with you, reads
> L14: It is built so that a capable model can do real work without being trusted with your secrets:
> L26: reads and writes. It runs as a handful of containers with Docker Compose or on Kubernetes, and

## 星数曲线

```mermaid
xychart-beta
    title "MarimerLLC/rockbot 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-29", "2026-12-24"]
    y-axis "stars" 37 --> 41
    line [38, 39, 40, 40]
```

2026-11-25 38 → 2026-12-24 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e508740b95be` · [字段定义](../../DATASET.md)*
