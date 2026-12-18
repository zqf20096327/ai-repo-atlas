# xuiltul/animaworks

⭐ 269 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/xuiltul/animaworks) · 个人维护

**多模型 AI agent 团队运行框架：给 AI 团队分工与记忆**

AnimaWorks 是一个开源框架，用于运行一支由多个 AI agent 组成的团队，每个成员（Anima）拥有角色、记忆与日程；用户在聊天中下达任务，团队可分工、互相检查结果并汇总决策。关键机制包括 Organization-as-Code（用文本定义角色、委派、记忆检索与审批权限）、脑启发式记忆的增长/巩固/遗忘，以及 Heartbeat/Cron 定时任务。安装需 Git 与 uv，模型用量计入用户的 Claude Code/Codex 套餐或 API 账单；Slack 与 Zoom 集成需额外配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 团队分工：角色、记忆、日程与互相检查机制
- Organization-as-Code：文本定义职责、完成标准与人工审批权限
- 多模型运行时：Claude/Codex/Gemini/Cursor/Ollama
- Heartbeat/Cron 定时与隔夜值守式任务

## 适用场景

- 组建一支自主分工、互相校验结果的 AI 团队处理任务
- 以文本定义角色与审批权限来管理 agent 组织
- 安排定时/隔夜自动运行的监控与研究任务

## 场景标签

`Agent 框架` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: AnimaWorks is an open-source framework for running a team of AI agents. Each member, called an **Anima**, has a role
> L58: ## Organization-as-Code
> L65: Schedule recurring work with Heartbeat and Cron. Slack messaging and joining Zoom meetings require additional setup

## 星数曲线

```mermaid
xychart-beta
    title "xuiltul/animaworks 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-18"]
    y-axis "stars" 266 --> 270
    line [269, 268, 267, 268, 269, 269]
```

2026-11-19 269 → 2026-12-18 269（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8ab809fd7e8e` · [字段定义](../../DATASET.md)*
