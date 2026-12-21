# MarimerLLC/rockbot

⭐ 40 · C# · MIT · 推送 2026-12-20 · [GitHub](https://github.com/MarimerLLC/rockbot) · 组织维护

**云原生个人 AI Agent：代管邮件日历与文件，密钥不交给模型**

一个全天候运行的个人 AI Agent：通过 MCP 服务器读写邮件、日历与文件，经 A2A 与其他 Agent 协作，支持定时任务与变更监听，重要操作前须经批准。架构上由三部分组成：小内核（会话序列化、模型循环）、持有全部凭证的 Bridge、无外网的沙箱容器，模型代码只在沙箱运行。以 Docker Compose 三容器部署，CLI 与 Web 客户端交互，内置模型别名、重试、降级链与用量记录。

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

- 模型永不持有凭证：Bridge 统一持有模型/MCP/OAuth 密钥并作为唯一出口
- 模型生成的代码仅在无外网的沙箱容器内运行
- 支持 Anthropic 模型与任意 OpenAI 兼容自托管端点
- 内置重试、限流冷却与按序降级的模型回退链，并记录每次调用用量与成本

## 适用场景

- 让 Agent 代为收发邮件、安排日程并整理文件
- 部署自己的 MCP 服务器集合供 Agent 检索与调用
- 在本地自托管模型端点上运行个人 Agent 而不暴露密钥
- 设置定时后台任务并经批准门执行重要操作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: RockBot is a personal AI agent that works for you around the clock: it chats with you, reads
> L24: The agent itself is small: a kernel (durable inbox, a serializer per session, one model loop), a
> L94: RockBot runs as three containers with Docker Compose:

## 星数曲线

```mermaid
xychart-beta
    title "MarimerLLC/rockbot 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-11-29", "2026-12-21"]
    y-axis "stars" 37 --> 41
    line [38, 39, 40, 40]
```

2026-11-22 38 → 2026-12-21 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `87a102d43ba1` · [字段定义](../../DATASET.md)*
