# Agenta-AI/agenta

⭐ 5,012 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Agenta-AI/agenta) · [官网](http://www.agenta.ai) · 组织维护 · 中文 README

**团队协作构建与运行 AI agent 的开源工作区**

Agenta 是一个开源工作区，用户通过对话构建可自动执行工作的 agent，并与团队共享。关键机制包括：多用户与角色权限管理、每个 agent 的独立沙箱与工具读写权限控制、按计划或事件触发的自动化运行、每次运行的追踪与成本记录，以及 agent 的记忆与自建技能。agent 可在 Web 应用或 Slack、Telegram、WhatsApp Business 中使用，支持自托管，MIT 许可。README 未给出本地完整安装命令，提供 Cloud 试用与通过 npx 安装自托管技能的引导路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过对话构建 agent，支持 Slack/Telegram/WhatsApp 多渠道使用
- 定时与事件触发的自动化，运行历史与成本追踪
- 每 agent 独立沙箱、模型凭证隔离、逐 agent 工具权限控制
- 通过 MCP 与 Composio 连接 1,000+ 应用，支持 Ollama 自托管模型

## 适用场景

- 为 IT 运维、销售、HR 等团队工作构建共享的自动化 agent
- 让 agent 在 Slack 中响应团队与客户的请求
- 将周期性工作（如竞品追踪、线索筛选）配置为定时自动化
- 自托管并用自己的模型运行团队 agent 平台

## 场景标签

`工作流自动化` `LLM 可观测性` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L59: Agenta is an open-source workspace where you build specialized agents that automate and augment your work.
> L123: **Integrations.** Connect your agents through MCP, or to more than 1,000 apps through Composio, including Gmail, S
> L166: These coding agents provide the execution layer that plans work and uses tools. Agenta adds the shared workspace a

## 星数曲线

```mermaid
xychart-beta
    title "Agenta-AI/agenta 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4928 --> 5019
    line [4935, 4939, 4940, 4944, 4948, 4950, 4954, 4958, 4961, 4964, 4970, 4972, 4980, 4987, 4992, 4991, 4992, 4990, 4994, 4996, 5000, 5003, 5004, 5008, 5011, 5012]
```

2026-11-25 4,935 → 2026-12-24 5,012（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `c5066ac6a19a` · [字段定义](../../DATASET.md)*
