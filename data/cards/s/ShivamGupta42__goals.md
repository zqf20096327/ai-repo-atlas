# ShivamGupta42/goals

⭐ 18 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ShivamGupta42/goals) · 个人维护

**Claude Code/Codex 的目标工作流插件：可读计划+步骤证据**

以 CLI + 插件形式运行在 Claude Code 与 Codex 之上的工作流层：把用户目标拆成带假设与方案的步骤计划，每步须有实际运行通过的证据才标记完成，决策以通俗语言记录并可审计；计划、证据、历史均存于用户自有的纯文本文件，可在新会话或另一 agent 中恢复。含可手编辑的偏好记忆（observation/preference 两文件）、循环结束前的证据重跑，以及可选的停止闸门（阶段重试上限与 token 上限）。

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

- 每步须提交实际运行通过的证据，结束时重跑全部检查
- 计划/决策/证据/历史以纯文本文件存储，可跨会话与跨 agent 恢复
- observation/preference 双文件记忆，偏好仅由用户确认后生效
- 可选停止闸门：阶段重试上限与 token 上限（GOALS_ENFORCE=1）

## 适用场景

- 让 AI agent 长时间执行开发任务时保持按计划推进
- 非开发者用自然语言描述目标并审批关键决策
- 跨会话恢复长任务，保留进度与交接说明
- 对 agent 的每个决策留有可读的审计轨迹

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Goals is an open-source plugin for Claude Code and Codex that helps an AI agent
> L62: Goals runs the **workflow**; your AI assistant (Claude Code, Codex, …) does the **work**.
> L65: Under the hood it's a small **CLI plus a plugin**, working over **plain files in

## 星数曲线

```mermaid
xychart-beta
    title "ShivamGupta42/goals 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-04 17 → 2027-01-02 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `f3980a8f0785` · [字段定义](../../DATASET.md)*
