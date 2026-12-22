# pardnchiu/Agenvoy

⭐ 744 · Go · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/pardnchiu/Agenvoy) · [官网](https://agenvoy.com/) · 个人维护 · 中文 README

**本地常驻 AI Agent 工具：一句话让模型执行任务并自建工具**

以单个 Go 二进制运行的本地 agent harness：作为守护进程 24/7 在用户机器上运行，把对话请求拆解为步骤、调用或自动生成工具（沙盒测试后复用），并通过 MCP server 向 Claude Code、Codex 等其他 agent 共享工具库。支持一句话创建 cron 定时任务并推送结果到 Telegram/Discord、三层记忆、按任务路由多模型（含 OpenAI 兼容端点）、七点生命周期钩子与失败工具自我重写。会话与凭据留在本机 SQLite 与系统钥匙串，命令默认在 macOS sandbox-exec / Linux bwrap 沙盒中执行。支持 macOS/Linux 原生运行，Windows 经 WSL，Android 经内置 Terminal 或 Termux+Ubuntu。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无合适工具时自动调用无密钥公共 API 或编写、沙盒测试并注册新工具
- 作为 MCP server，把全部沙盒工具共享给 Claude Code、Codex 等外部 agent
- 一句话创建一次性/cron 定时任务，结果推送到 Telegram 与 Discord
- 三层记忆：上下文窗口、语义向量检索、SQLite 全文归档

## 适用场景

- 让 agent 查询实时数据、整理本地文件、完成多步任务
- 用一句话把重复工作变成定时自动化并推送结果
- 为多个 AI agent 提供统一共享的工具库
- 通过 Ollama/LM Studio 让提示词不出本机

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L121: - **Connects models and external services freely** — Route models by task and configure image generation, STT, TTS
> L229: OpenClaw, Hermes Agent, DeepSeek Harness and pi are TypeScript or Python projects; Agenvoy's core is a single Go b
> L235: |Multi-model dispatch|Eleven providers behind one interface plus any OpenAI-compatible endpoint; each task is rout

## 星数曲线

```mermaid
xychart-beta
    title "pardnchiu/Agenvoy 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 622 --> 766
    line [634, 642, 662, 671, 679, 690, 693, 697, 695, 699, 684, 688, 693, 700, 710, 716, 724, 729, 738, 743, 754, 751, 746, 743, 744]
```

2026-11-23 634 → 2026-12-22 744（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3bfa2921b951` · [字段定义](../../DATASET.md)*
