# Himanshu-Sangshetti/awesome-managed-deep-agents

⭐ 4 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Himanshu-Sangshetti/awesome-managed-deep-agents) · [官网](https://ls-agents.pages.dev/) · 个人维护

**LangSmith 托管代理的开源模板社区目录**

收录面向 LangSmith Managed Agents 的开源代理模板，含 Sales Agent、Chief of Staff、Agent Ops 三个模板。每个模板既可作为技能通过 npx 一行命令添加到 Claude Code、Codex 等编码代理，也可作为完整项目在本地用 uv 运行后部署到 LangSmith 定时或 Slack 运行。模板以 instructions.md 定义角色、skills/<name>/SKILL.md 定义任务步骤（playbook）。MIT 许可，独立社区项目，需 Node.js 22+ 与 Anthropic API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 个代理模板：销售助手、幕僚长（收件箱分诊）、Agent Ops（监控 LangSmith 运行）
- 一行 npx skills add 命令接入 Claude Code/Codex/OpenCode/Gemini CLI/Cursor
- 每个模板为完整 LangSmith 项目，支持本地运行、定时任务与 Slack 部署
- 以 instructions.md 与 SKILL.md 组织可复用的 playbook，可自行修改

## 适用场景

- 为销售通话准备客户简报并起草跟进邮件
- 分诊收件箱并追踪未兑现的承诺事项
- 检查自己代理在 LangSmith 上的失败、延迟与成本变化
- 把代理模板部署为定时任务或 Slack 机器人

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source agent templates for LangSmith Managed Agents.
> L7:  Add one to Claude Code, Codex, OpenCode, Gemini CLI or Cursor with one line.
> L57: Each template is also a complete LangSmith Managed Agents project with its own instructions, skills and setup guide

## 星数曲线

```mermaid
xychart-beta
    title "Himanshu-Sangshetti/awesome-managed-deep-agents 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-23 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2b8a0057eae8` · [字段定义](../../DATASET.md)*
