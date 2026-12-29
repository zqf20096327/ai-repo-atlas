# nairiai/nairid

⭐ 26 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/nairiai/nairid) · [官网](https://nairi.ai) · 个人维护

**连接 AI 编码助手与 Slack/Discord 的守护进程**

nairid 是 Nairi 平台的守护进程，运行 AI 编码代理并将其接入 Slack、Discord 等团队协作平台。支持三种编码助手：Claude Code（默认）、Codex、OpenCode，可自主创建分支、修改代码并提交 PR。运行依赖 Git、GitHub CLI 与 Nairi 平台 API key，提供会话超时控制、日志管理、优雅关停（SIGTERM 排空）等运维配置。README 警告 bypass 权限模式下协作者可在宿主机执行任意命令，建议容器或隔离环境运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Claude Code、Codex、OpenCode 三种编码代理，可通过 --agent 切换
- 在 Slack/Discord 中触发代理，自主创建分支、修改代码并生成 PR
- 提供单次会话超时、日志保留 7 天、SIGTERM 优雅关停等守护进程配置
- 提供 macOS/Linux/Windows 的 Intel 与 ARM 原生二进制

## 适用场景

- 在 Slack 里让 AI 编码代理处理仓库任务并提交 PR
- 团队为 AI 代理配置独立 GitHub 账号做自动化协作
- 在容器或隔离服务器上以 bypass 模式运行编码代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: The Nairi daemon - runs your AI coding agents and connects them to the Nairi platform. nairid bridges AI assistants 
> L5: ### Supported AI Assistants
> L9: - **OpenCode**: Open-source AI coding agent with multi-provider model support

## 星数曲线

```mermaid
xychart-beta
    title "nairiai/nairid 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-22", "2026-12-29"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-30 25 → 2026-12-29 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3469702243c7` · [字段定义](../../DATASET.md)*
