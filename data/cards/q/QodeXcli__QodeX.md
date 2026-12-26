# QodeXcli/QodeX

⭐ 32 · TypeScript · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/QodeXcli/QodeX) · [官网](https://qodexcli.github.io/QodeX/) · 组织维护

**本地优先的终端 AI 编码代理 CLI，驱动本地模型改代码**

QodeX 是一个运行在终端的本地优先编码代理 CLI，默认通过 Ollama/LM Studio 使用 Qwen3-Coder 等本地模型，云模型（Claude/GPT/Gemini/DeepSeek）需显式启用。围绕模型循环提供确定性护栏：语法门、完成门、按语言的自动校验（tsc/eslint/ruff/go vet 等）、交互式 diff 审批、git 沙箱与可选 Docker shell 隔离。另含技能自改进循环、本地分层记忆、100+ 内置工具、Telegram/Discord/Slack 机器人接入、定时任务调度与 Token 缓存优化。Apache-2.0，支持英语与波斯语。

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

- 默认本地模型（Qwen3-Coder via Ollama/LM Studio），云模型需 opt-in
- 确定性护栏：语法门/完成门/自动校验/git 沙箱/Docker shell
- 100+ 内置工具与任意 MCP 服务器接入
- 自改进技能循环、本地分层记忆与 cron 定时任务

## 适用场景

- 在终端用本地模型读取、编辑并验证代码改动
- 无人值守的定时任务（沙箱分支上验证后开 PR）
- 通过 Telegram/Discord/Slack 从手机驱动同一个代理
- 在隔离容器中运行 shell 命令保护宿主机

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Most agent CLIs are a rented brain with a terminal skin. QodeX is the opposite: a **local-first agentic coding CLI**
> L25: - **Local-first & private** — runs entirely on *your* models (Qwen-Coder via Ollama / LM Studio); your code never l

## 星数曲线

```mermaid
xychart-beta
    title "QodeXcli/QodeX 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 30 --> 34
    line [33, 31, 32, 32]
```

2026-11-27 33 → 2026-12-26 32（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `65e62ad7deef` · [字段定义](../../DATASET.md)*
