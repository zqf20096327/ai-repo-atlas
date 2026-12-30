# lsegal/aviary

⭐ 14 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/lsegal/aviary) · [官网](https://aviary.bot) · 个人维护

**自托管 AI agent 平台：接入聊天渠道并调度任务**

Aviary 是一个自托管的 AI 助手/agent 平台：将 AI agent 接入 Slack、Signal、Discord 等聊天渠道，支持文本与语音对话、cron 与文件监视的定时任务、把对话转为工作流，并提供 MCP 工具与浏览器任务能力（Docker 镜像内置 Chromium）。提供终端 CLI 与浏览器控制面板（默认端口 16677）两种使用方式。安装途径覆盖 Homebrew/Scoop/cURL 脚本/二进制/Docker/go install；skills 安装步骤需 Node.js 的 npx。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 Slack、Signal、Discord 等渠道，支持文本与语音对话
- cron 与文件监视两类定时任务，对话可转为工作流
- Docker 镜像内置 Chromium、whisper.cpp 与 ffmpeg，开箱即用
- 提供 MCP 工具集与 Web 控制面板、CLI 双入口

## 适用场景

- 把自有的 AI 模型接入 Slack/Discord 与团队对话
- 让 agent 定时执行周期性任务（如盯 GitHub issue 修复）
- 在终端或浏览器里统一管理多个 agent

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L11: Aviary is where your AI agents live. Hook them up to Slack, Signal, or Discord. Talk by text or voice, give them re
> L109: |Configuration|`aviary.yaml` walkthrough — providers, agents, channels, tasks|

## 星数曲线

```mermaid
xychart-beta
    title "lsegal/aviary 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-16", "2026-12-21", "2026-12-30"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-01 12 → 2026-12-30 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e7b88aefec30` · [字段定义](../../DATASET.md)*
