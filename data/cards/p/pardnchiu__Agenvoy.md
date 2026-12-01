# pardnchiu/Agenvoy

⭐ 693 · Go · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/pardnchiu/Agenvoy) · [官网](https://agenvoy.com/) · 个人维护 · 中文 README

**本地常驻 AI agent 工具框架：一句话建工具并跨 agent 共享**

以单个 Go 二进制运行于本机的 agent harness：守护进程常驻，将对话拆解为步骤、调用或自动生成工具（先调用免密钥公共 API，无合适则编写脚本工具并沙箱测试后留存复用），支持一句话创建 cron 定时任务、三层记忆（上下文/向量检索/SQLite 归档）、子 agent 协作与七点生命周期钩子。同时作为 MCP server 向 Claude Code、Codex 等开放同一工具库。数据存于本地 SQLite，凭据入 OS keychain，命令默认在 macOS sandbox-exec / Linux bubblewrap 沙箱执行。安装脚本支持 macOS/Linux，Windows 需经 WSL，Android 经内置 Terminal 或 Termux+Ubuntu。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自动工具生成：无工具可用时写脚本、沙箱测试并注册复用
- 内置 MCP server，向 Claude Code/Codex/Cursor 等共享同一工具库
- 一句话创建一次性与 cron 定时任务，结果可推送 Telegram/Discord
- 三层记忆与命令沙箱执行（sandbox-exec/bubblewrap）

## 适用场景

- 让 agent 查询实时数据（天气、股价）并定时推送结果
- 检索并回答本地文件问题（File Search / RAG）
- 多 agent 共享一套自动生成的工具库
- 通过 Telegram/Discord 远程操控本机 agent

## 场景标签

`AI 助手` `RAG` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Say what you need in one sentence; it builds the tool, sandbox-tests it, and shares it with Claude Code, Codex and 
> L206: OpenClaw, Hermes Agent, DeepSeek Harness and pi are TypeScript or Python projects; Agenvoy's core is a single Go b
> L244: ## Providers

## 星数曲线

```mermaid
xychart-beta
    title "pardnchiu/Agenvoy 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 477 --> 901
    line [642, 701, 762, 809, 866, 512, 570, 580, 586, 594, 599, 603, 604, 608, 615, 618, 621, 624, 628, 634, 642, 662, 671, 679, 690, 693, 693]
```

2026-10-29 642 → 2026-12-01 693（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e53a3cc90ce9` · [字段定义](../../DATASET.md)*
