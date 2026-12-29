# dmarchevsky/lettuce

⭐ 10 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/dmarchevsky/lettuce) · 个人维护

**自托管个人 AI 助手：带持久记忆、定时任务与工具的手机端 agent**

自托管端到端的个人 AI 助手 Web 应用：移动优先 PWA 前端加驱动 Letta agent 服务器的后端。每个 agent 拥有可浏览、可 diff 的版本化记忆存储，支持 cron 定时任务、真实 shell/文件工具、SearXNG 网页搜索、Gmail/Calendar 接入及任意 MCP 服务器；支持 Telegram/Slack/WhatsApp 通道、子 agent 与 GitHub PR 监控。单用户设计，无多用户隔离；不含模型本体，需自行接入 llama.cpp 等模型服务。Docker Compose 部署，全部持久化数据存于单一目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 版本化记忆存储：可按文件夹树或 [[links]] 图浏览，带完整历史
- cron 定时任务与子 agent，回合在关闭标签页后仍继续
- 真实工具：shell、文件工作区（内置 git）、自托管 SearXNG 搜索、MCP 服务器
- 手机优先 PWA，推送完成/失败/需审批通知

## 适用场景

- 在自己机器上运行一个数据不出本机的私人助手
- 每天定时让 agent 汇报信息并推送到手机
- 通过 Telegram/Slack/WhatsApp 与 agent 交互分派任务
- 让 agent 代为监控 GitHub PR 与 Actions 运行

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L4:  A self-hosted personal AI assistant you can actually live in.
> L37: This repo is the web app: a mobile-first progressive web app plus the backend
> L138: - **Single-user by design (v1).** One owner per install; there is no per-user

## 星数曲线

```mermaid
xychart-beta
    title "dmarchevsky/lettuce 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-28 10 → 2026-12-29 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ba90502f50a6` · [字段定义](../../DATASET.md)*
