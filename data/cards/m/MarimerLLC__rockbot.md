# MarimerLLC/rockbot

⭐ 40 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/MarimerLLC/rockbot) · 组织维护

**云端自主个人 AI agent：安全地代管邮件、日历与任务**

以少量容器运行的 24 小时个人 agent：内核（持久收件箱、会话串行化、单一模型循环）+ 沙箱 shell + 约十个工具，通过 MCP 服务器读写邮件、日历与文件，经 A2A 与其他 agent 协作，支持定时任务、变更监视与重要操作前的审批门。核心机制是凭证桥（bridge）：模型与沙箱均不持有任何密钥，bridge 是唯一出网通道，安全边界以代码而非提示词实现。支持 Anthropic 与任意 OpenAI 兼容自托管端点，含模型别名、重试、冷却与 fallback 链及用量记录。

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

- bridge 集中持有全部凭证，模型与沙箱零密钥，唯一出网通道
- 模型写的代码仅在与外网隔离的沙箱容器中运行
- 模型别名 + 重试/限速/冷却/fallback 链与每日花费上限
- Docker Compose/Kubernetes 部署，CLI 与 Blazor Web UI 双客户端

## 适用场景

- 让 agent 全天候处理我的邮件、日历与文件操作
- 通过 MCP 接入自己的服务并由 agent 执行定时与监视任务
- 自托管 OpenAI 兼容模型驱动个人 agent，密钥不交给模型

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: RockBot is a personal AI agent that works for you around the clock: it chats with you, reads
> L16: - **The model never holds a credential.** A bridge holds every key (model providers, MCP
> L24: The agent itself is small: a kernel (durable inbox, a serializer per session, one model loop), a

## 星数曲线

```mermaid
xychart-beta
    title "MarimerLLC/rockbot 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-29", "2026-12-23"]
    y-axis "stars" 37 --> 41
    line [38, 39, 40, 40]
```

2026-11-24 38 → 2026-12-23 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bf6f68082921` · [字段定义](../../DATASET.md)*
