# MarimerLLC/rockbot

⭐ 41 · C# · MIT · 推送 2026-12-31 · [GitHub](https://github.com/MarimerLLC/rockbot) · 组织维护

**云端个人 AI agent：替你收发邮件/日历/文件，重要操作先征求批准**

云原生个人 AI agent，通过 MCP 服务器读写邮件、日历、文件等服务，通过 A2A 与其他 agent 协作，支持定时任务、变更监听与审批门。架构上由小型 kernel、持有全部凭证的 bridge 和无外网的 sandbox 三容器组成，模型本身不持有任何密钥，模型写的代码只在沙箱运行。提供 CLI（dotnet 运行）与 Blazor Web UI 两个客户端，沙箱内置 pandoc/LibreOffice/Python 办公库。v1 事件驱动框架保留在 rockbot-v1 分支，以 NuGet 包发布。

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

- 凭证桥接设计：模型永不持有密钥，bridge 是唯一对外通道
- 模型生成代码仅在无外网的沙箱容器中运行
- MCP 与 A2A 双向集成，支持回调、资源监听与长任务
- 模型别名与重试/限流/冷却/fallback 链，用量按实际应答模型记账

## 适用场景

- 让 agent 全天候处理邮件、日历与文件事务，重要动作前人工审批
- 在本地或 Kubernetes 上部署一个不接触明文密钥的个人助理
- 通过定时任务和 spawn 后台运行执行周期性工作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: RockBot is a personal AI agent that works for you around the clock: it chats with you, reads
> L16: - **The model never holds a credential.** A bridge holds every key (model providers, MCP
> L26: reads and writes. It runs as a handful of containers with Docker Compose or on Kubernetes, and

## 星数曲线

```mermaid
xychart-beta
    title "MarimerLLC/rockbot 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 39 --> 42
    line [40, 41, 41]
```

2026-12-03 40 → 2027-01-01 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ed72f7ae927b` · [字段定义](../../DATASET.md)*
