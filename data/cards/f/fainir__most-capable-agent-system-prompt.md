# fainir/most-capable-agent-system-prompt

⭐ 904 · Shell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/fainir/most-capable-agent-system-prompt) · [官网](https://github.com/fainir/agent-harness) · 个人维护

**一段系统提示词：让 Claude Code/Codex/Cursor 类 agent 自主规划并持续推进任务**

以 MIT 许可发布的免费文本提示词（约 2,950 行），粘贴给 Claude Code、Codex、Cursor 等可读写文件并执行命令的 agent，使其建立任务计划文件（AGENTS.md/plan.md/tasks.md 等）、自检验证、文件记忆与自我改进循环，并在长任务中持续运行。提供 74 行短版适配 CLAUDE.md/AGENTS.md。限制：纯文本无工具专属语法，效果依赖所用模型的上下文长度与 agentic 能力；建议在 git 专用文件夹中运行并保留审批设置。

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

- 单次粘贴引导 agent 搭建文件化项目操作系统（plan/tasks/knowledge/FAILURE 等文件）
- 支持 harness-wrapper（围绕现有 agent）与 native runtime（基于 Agent SDK）两种模式
- 74 行短版可写入 AGENTS.md/CLAUDE.md
- 停止规则：持续到当前里程碑实现并验证，或遇到真实阻塞

## 适用场景

- 让编码 agent 在仓库内自主规划、验证并持续推进任务
- 为多会话工作建立文件化记忆与任务队列
- 基于 Claude Agent SDK 搭建自建运行时的起点提示词

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **One prompt that turns Claude Code, Codex or Cursor into an agent that plans, checks its own work, remembers and ke
> L7: Left alone, most agent sessions forget everything between runs, call work done without checking it, and stall once a
> L18: 2. Start your agent in an empty folder (or in the repo you want it to extend) and paste the prompt as your first me

## 星数曲线

```mermaid
xychart-beta
    title "fainir/most-capable-agent-system-prompt 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 889 --> 905
    line [890, 891, 893, 895, 896, 898, 900, 901, 902, 903, 904]
```

2026-12-02 890 → 2026-12-31 904（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a63beb30d44e` · [字段定义](../../DATASET.md)*
