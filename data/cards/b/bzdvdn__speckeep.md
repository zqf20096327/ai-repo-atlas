# bzdvdn/speckeep

⭐ 43 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/bzdvdn/speckeep) · [官网](https://bzdvdn.github.io/speckeep/) · 个人维护

**为 AI 编码代理提供基于纯文件的规格驱动开发流程与可追溯管理**

一个 Go 编写的单二进制 CLI，将规格（spec）、计划、任务与基于证据的可追溯记录保存在纯文本文件中，解决 AI 编码代理跨会话丢失上下文、偏离需求的问题。工作流为 constitution→spec→inspect→plan→tasks→implement→archive 的阶段链，每个任务需附 `Proof:` 证据才能完成，并提供 `guard` CI 门禁检查特性是否可关闭。通过 skills-first 方式为 19 个编码代理生成技能文件，支持从 OpenSpec/Spec Kit 导入迁移。使用 AI 代理的团队是其目标用户。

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

- 规格与任务带稳定 ID（AC-*/RQ-*），任务以 Proof: 条目实现可追溯
- 19 个代理适配器（Claude Code、Codex、Cursor、aider 等），以 skills-first 方式生成各代理的技能文件
- CI 门禁 `speckeep guard` 与 GitHub Action，机器可验证特性是否可关闭
- 支持 OpenSpec/Spec Kit 包导入迁移与单二进制 CLI 分发

## 适用场景

- 让 AI 编码代理在多个会话间保持对需求与任务的一致理解
- 在 CI 中检查被代理修改的每个特性是否满足关闭条件
- 为大型仓库生成模块级 CONTEXT.md 帮助代理快速上手
- 将既有 OpenSpec/Spec Kit 特性包迁移到本工具的文件布局

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Strict, lightweight spec-driven development for coding agents.** `speckeep` keeps specs, plans, tasks, and tracea
> L38: - **19 agent adapters** — Claude Code, Codex, Cursor, Copilot, OpenCode, aider, Amazon Q, Gemini, Jules, Cline, Dev
> L82: Agent support is **skills-first**: `speckeep init --agents opencode,claude` lays a composite SpecKeep `sdd` skill p

## 星数曲线

```mermaid
xychart-beta
    title "bzdvdn/speckeep 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 39 --> 44
    line [40, 42, 43, 43]
```

2026-12-03 40 → 2026-12-06 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `d62a6d67c37b` · [字段定义](../../DATASET.md)*
