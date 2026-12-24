# fainir/most-capable-agent-system-prompt

⭐ 902 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/fainir/most-capable-agent-system-prompt) · [官网](https://aiyourwork.chat/guides/lead-follow-up-for-service-companies?utm_source=github&utm_medium=about&utm_campaign=lead-follow-up-demo-en#sample-enquiry) · 个人维护

**给 coding agent 用户的系统提示词，让 agent 自建自我改进 agent 系统**

一份可复制粘贴的系统提示词：粘贴到 Claude Code、Codex、Cursor 等 coding agent 中，agent 会立即开始搭建一个持久化的自我改进 agent 系统。提示词给出完整架构与运行规则：任务图、验证闭环、文件式记忆（AGENTS.md/plan.md/tasks.md 等）、evals、治理与自我改进循环。README 另提供 macOS/Linux 终端复制命令，以及大量可执行的验证练习示例（CSV 清理、发布检查、SQL 报表核查等）。MIT 许可。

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

- 单份系统提示词驱动 agent 搭建任务图、验证、记忆、治理与自我改进循环
- 文件式项目操作系统（AGENTS.md、plan.md、tasks.md 等）使任意兼容 agent 可接续工作
- 提供 macOS/Linux 终端一键复制提示词的命令
- 附带多个带验证步骤的首个任务练习

## 适用场景

- 让 coding agent 为日常计算机工作搭建可跨会话延续的 agent 系统
- 为长周期项目建立带验证与记忆的工作流
- 试用提示词的示例任务来验证 agent 输出

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: A copy-paste system prompt for people who use coding agents like Claude Code, Codex, or Cursor: paste it in, and you
> L13: Left alone, most agent sessions forget everything between runs, call work done without checking it, and stall once 
> L96: 2. Start your agent in an empty folder (or in the repo you want it to extend) and paste the prompt as your first me

## 星数曲线

```mermaid
xychart-beta
    title "fainir/most-capable-agent-system-prompt 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 888 --> 903
    line [889, 890, 891, 893, 895, 896, 898, 900, 901, 902, 902]
```

2026-11-25 889 → 2026-12-24 902（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b2d4692bdce7` · [字段定义](../../DATASET.md)*
