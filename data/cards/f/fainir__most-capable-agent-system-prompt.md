# fainir/most-capable-agent-system-prompt

⭐ 902 · Shell · MIT · 推送 2026-12-25 · [GitHub](https://github.com/fainir/most-capable-agent-system-prompt) · [官网](https://dashob.com/agent-wall?utm_source=github&utm_medium=about&utm_campaign=system-prompt) · 个人维护

**一段系统提示词：让 Claude Code/Codex/Cursor 式 agent 自主规划并持续工作**

以纯文本提示词形式分发的开源资源（MIT 许可），粘贴到 Claude Code、Codex、Cursor 等可读写文件并运行命令的 agent 中，指示其建立任务计划、自检验证、基于文件的记忆（AGENTS.md、plan.md、tasks.md 等）与自我改进循环。提供约 2,950 行完整版与 74 行短版（适配 CLAUDE.md/AGENTS.md 行数与字节限制），支持 harness-wrapper 与 native runtime 两种构建路径，通过 curl 复制或作为首条消息/系统提示词使用。README 提示应在 git 管理的专用文件夹中运行，保留审批设置。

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

- 完整版约 2,950 行/约 23,000 tokens，另有 74 行短版适配 AGENTS.md 与 CLAUDE.md
- 指示 agent 构建文件化项目操作系统，兼容 agent 可仅凭文件夹接续工作
- 无工具专属语法，声明适用于任何能读写文件并运行 shell 命令的 agent
- 支持 harness-wrapper 与 native runtime（基于 Agent SDK）两种模式

## 适用场景

- 让 agent 在长任务中保持记忆并持续工作到验证完成
- 为现有仓库搭建任务规划与自检验证的工作流
- 在多个兼容 agent 间用统一的文件协议接续项目

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: **One prompt that turns Claude Code, Codex or Cursor into an agent that plans, checks its own work, remembers and ke
> L18: 2. Start your agent in an empty folder (or in the repo you want it to extend) and paste the prompt as your first me
> L38: - Set up a file-based project operating system (`AGENTS.md`, `plan.md`, `tasks.md`, `knowledge.md`, `FAILURE.md`, a

## 星数曲线

```mermaid
xychart-beta
    title "fainir/most-capable-agent-system-prompt 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-23", "2026-12-26"]
    y-axis "stars" 889 --> 903
    line [890, 891, 893, 895, 896, 898, 900, 901, 902, 902]
```

2026-11-27 890 → 2026-12-26 902（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `cb5295ac9989` · [字段定义](../../DATASET.md)*
