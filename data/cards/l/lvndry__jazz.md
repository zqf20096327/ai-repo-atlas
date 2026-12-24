# lvndry/jazz

⭐ 57 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/lvndry/jazz) · [官网](https://lvndry.github.io/jazz/) · 个人维护

**单文件定义 agent 的运行框架：终端/脚本/聊天多端运行**

TypeScript 编写的 agent harness：在一个 JSON 文件中定义主模型、伴随模型、persona、工具与权限，运行时提供循环、护栏与权限审批机制。同一 agent 可在终端 REPL、脚本、定时任务、GitHub Action、Telegram/Discord 等多个 surface 运行，共享工具与记忆；bot 会话内直接请求权限，其他场景通过 notify target 转移到手机审批。安装脚本产出单个自包含二进制，也支持 npm 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 个 provider 支持，含 OpenAI、Anthropic、Google、Mistral、Groq、OpenRouter 与本地运行时
- 单 JSON 文件定义 agent：主模型、伴随模型、persona、工具、权限
- 多 surface 运行：终端、脚本、cron、GitHub Action、Telegram/Discord/iMessage/WhatsApp bot
- 按能力组合模型：推理用主模型，图像/音频/视频绑定各自伴随模型

## 适用场景

- 无人值守运行的自动化 agent，带权限审批流程
- 用 GitHub Action 自动审查仓库的 pull request
- 通过 Telegram/Discord bot 自建个人助手
- 定时工作流如每日晨报天气与日程提醒

## 场景标签

`Agent 框架` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L9: Jazz is an agent harness: the loop, guardrails, and surfaces that turn a model into an
> L10: agent you can run unattended. You define the agent: primary and companion models, a persona, tools, and
> L23: 26 providers are supported, including OpenAI (with an API key or a ChatGPT Plus/Pro plan), Anthropic (with an API k

## 星数曲线

```mermaid
xychart-beta
    title "lvndry/jazz 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-20", "2026-12-24"]
    y-axis "stars" 54 --> 58
    line [55, 56, 57, 57]
```

2026-11-25 55 → 2026-12-24 57（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `acc19c95be8a` · [字段定义](../../DATASET.md)*
