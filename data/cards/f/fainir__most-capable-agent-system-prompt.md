# fainir/most-capable-agent-system-prompt

⭐ 904 · Shell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/fainir/most-capable-agent-system-prompt) · [官网](https://github.com/fainir/agent-harness) · 个人维护

**让 Claude Code/Codex/Cursor 自主规划与自查的系统提示词**

一份约 2,950 行的纯文本系统提示词，外加 74 行的 AGENTS.md/CLAUDE.md 简版：粘贴给支持读写文件与运行命令的 agent 后，指示其检查工作区、建立文件化的任务与记忆系统（plan.md、tasks.md、knowledge.md 等），并通过验证、记忆更新与自我改进循环持续推进任务至完成。提示词本身不含工具特定语法，效果依赖所用模型的上下文长度与 agent 能力；作者提醒在受控目录并保留审批设置下运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一次粘贴后 agent 自动建立任务图、验证与文件化记忆
- 支持 harness-wrapper 与 native runtime 两种实施模式
- 提供 74 行适配 AGENTS.md/CLAUDE.md 的简版及项目模板
- 纯文本无工具特定语法，适配多种 agent 工具

## 适用场景

- 让 agent 长时间自主推进任务并持续记忆上下文
- 为现有项目补充 AGENTS.md/CLAUDE.md 工作规范
- 在现有代码库上由 agent 先检查再扩展

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **One prompt that turns Claude Code, Codex or Cursor into an agent that plans, checks its own work, remembers and ke
> L18: 2. Start your agent in an empty folder (or in the repo you want it to extend) and paste the prompt as your first me
> L46: - Set up a file-based project operating system (`AGENTS.md`, `plan.md`, `tasks.md`, `knowledge.md`, `FAILURE.md`, a

## 星数曲线

```mermaid
xychart-beta
    title "fainir/most-capable-agent-system-prompt 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 890 --> 905
    line [891, 893, 895, 896, 898, 900, 901, 902, 903, 904, 904]
```

2026-12-03 891 → 2027-01-01 904（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8a476ffa2af1` · [字段定义](../../DATASET.md)*
