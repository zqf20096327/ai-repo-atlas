# bzdvdn/speckeep

⭐ 54 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/bzdvdn/speckeep) · [官网](https://bzdvdn.github.io/speckeep/) · 个人维护

**给编码 agent 的任务卡工作流：每张卡带可核验证据**

以 Go 编写的 CLI 工具，围绕 Proof Cards 概念组织 AI 编码工作流：每个交付物一张任务卡（do.md/spec.md/tasks.md），完成的任务必须附 Proof 证据行，check/guard/archive 命令据此阻断不合规收尾。通过 19 个 agent 适配器以 skills-first 方式向 Claude Code、Codex、Cursor 等工具的标准 skills 目录写入斜杠技能，CLI 本身作为确定性检查闸门；提供 OpenSpec/Spec Kit 导入迁移与 GitHub Action CI 门禁。面向使用 AI 编码 agent 的开发团队。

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

- Proof 证据机制：勾选任务缺少证据条目时 check 与归档被阻断
- 19 个 agent 适配器，以 skills 方式写入各工具的 skills 目录
- speckeep guard 作为 CI 门禁校验功能是否可关闭
- speckeep import 可迁移 OpenSpec/Spec Kit 包

## 适用场景

- 用 Claude Code/Codex 等 agent 开发时让需求与验收标准可追溯
- 跨会话交接时保留任务上下文与实现证据
- 在 CI 中拦截未满足验收标准的功能合并

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Proof Cards: task-first development for coding agents.** One card per deliverable, checked evidence for every clo
> L39: Teams using AI coding agents face a common problem: agents lose context between sessions, drift from requirements, 
> L46: - **19 agent adapters** — Claude Code, Codex, Cursor, Copilot, OpenCode, aider, Amazon Q, Gemini, Jules, Cline, Dev

## 星数曲线

```mermaid
xychart-beta
    title "bzdvdn/speckeep 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-26"]
    y-axis "stars" 39 --> 55
    line [40, 42, 43, 42, 54, 53, 54, 54]
```

2026-12-03 40 → 2026-12-26 54（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9f57a2c2b358` · [字段定义](../../DATASET.md)*
