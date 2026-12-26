# gyozahq/awesome-managed-deep-agents

⭐ 4 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/gyozahq/awesome-managed-deep-agents) · [官网](https://ls-agents.pages.dev/) · 组织维护

**LangSmith 托管 Agent 的开源模板集：销售/幕僚/运维三例**

面向 LangSmith Managed Agents 的社区模板目录，收录三个开源 agent 模板：Sales Agent（账号简报、跟进草拟、管线回顾）、Chief of Staff（收件箱分诊、未兑现承诺追踪）、Agent Ops（检查 LangSmith 运行的失败/延迟/成本变化）。每个模板既是可一行命令加入 Claude Code/Codex 等编码工具的技能，也是完整的可本地运行项目（uv 管理依赖、instructions.md 定义角色、SKILL.md 定义任务步骤即 playbook），支持定时任务与 Slack 部署，MIT 许可，默认模型需 Anthropic API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个模板可经 npx skills add 一行加入 Claude Code、Codex、OpenCode、Gemini CLI 或 Cursor
- 每个模板同时是完整 LangSmith Managed Agents 项目，可本地运行后部署
- 通过 instructions.md 与 SKILL.md 的 playbook 机制自定义任务步骤
- 支持定时任务、Slack 渠道与 LangSmith Tool Gateway 连接外部工具

## 适用场景

- 销售通话前生成账号简报并起草跟进邮件
- 分诊收件箱并追踪本周未兑现的承诺
- 监控自己 agent 在 LangSmith 上的失败、延迟与成本变化
- 把 agent 部署为定时任务或接入 Slack

## 场景标签

`AI 助手` `LLM 可观测性` · 领域:对话与助手

## 证据(README 行号)

> L5:  Open-source agent templates for LangSmith Managed Agents.
> L7:  Add one to Claude Code, Codex, OpenCode, Gemini CLI or Cursor with one line.
> L57: Each template is also a complete LangSmith Managed Agents project with its own instructions, skills and setup guide

## 星数曲线

```mermaid
xychart-beta
    title "gyozahq/awesome-managed-deep-agents 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-25 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ae68c4ac4bd5` · [字段定义](../../DATASET.md)*
