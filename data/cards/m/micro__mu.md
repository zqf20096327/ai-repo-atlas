# micro/mu

⭐ 448 · Go · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/micro/mu) · [官网](https://micro.mu) · 组织维护

**给个人用户/自托管者的 AI agent 工作区平台**

Mu 是一个可本地或服务器自托管的个人 AI 工作区，单个 Go 二进制同时提供服务器、Web 工作区与 CLI。内置助手 Micro 以对话方式代用户完成任务并生成应用，工作成果进入 Inbox/Apps，任务在 Work 中追踪。通过 Studio 描述即可创建应用、agent 与定时工作流；Services 为 agent 接入日历、笔记、搜索等工具，并支持经 MCP 连接其他助手；核心服务（笔记、日历）可在不选模型的情况下运行。采用 GNU AGPL v3 开源，另提及商业许可与支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Go 二进制自托管：服务器、Web 工作区与 CLI
- 内置助手 Micro 以自然语言生成应用、agent 与定时工作流
- Services 工具接入与 MCP 协议连接其他助手
- 可搭配本地或托管模型，核心服务无模型亦可运行

## 适用场景

- 自托管一个由 agent 代办事务的个人工作区
- 用自然语言描述并发布小型私人应用
- 为日历、笔记、搜索等工具配置 agent 定时任务

## 场景标签

`工作流自动化` `知识库管理` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: Mu powers Micro. Run it locally or install it on your server to host accounts, services, apps and agents.
> L11: Mu is a personal workspace where AI agents do work for you. Press **@** to open a conversation with Micro, the buil
> L22: - **Self-hosting** — Run the server, web workspace and CLI from one Go binary with a local or hosted model.

## 星数曲线

```mermaid
xychart-beta
    title "micro/mu 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-26", "2027-01-02"]
    y-axis "stars" 443 --> 449
    line [444, 445, 446, 447, 448, 448]
```

2026-12-16 444 → 2027-01-02 448（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d3c0985015f0` · [字段定义](../../DATASET.md)*
