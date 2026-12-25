# anton-abyzov/specweave

⭐ 179 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/anton-abyzov/specweave) · [官网](https://spec-weave.com) · 个人维护

**AI 编码 agent 的规格驱动开发 CLI：规格与交接存于 git**

一个 npm 发布的 CLI 工具，将开发意图沉淀为 spec.md（问题、范围、验收标准、任务）与追加式 ledger.jsonl，随代码一并提交，使 Claude Code、Codex、Cursor、Copilot 等工具可互相接续同一工作。核心机制："hand off/pick up" 两词交接、任务完成须附带通过的测试证据、自动交接阈值设置、HTML 时间线报告。以 7 个核心技能 + 4 个可选技能暴露给 agent，需 Node.js 20.12.0+，跟踪器同步（GitHub/Jira/Azure DevOps）为可选。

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

- 跨工具交接：hand off 释放任务声明，pick up 在其他工具/账号/机器恢复
- task done --run 拒绝失败测试，将退出码与输出存入 ledger 作为证据
- 技能插件覆盖 Claude Code（/sw:）与 Codex（$sw:），项目副本供 Grok 使用
- 可选同步 GitHub、Jira、Azure DevOps

## 适用场景

- 在 Claude Code 与 Codex 之间无缝续接未完成的开发任务
- 用验收标准与测试证据约束 AI 编码的完成判定
- 多 agent 并行开发时通过 ledger.jsonl 协调任务认领

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L85: The CLI is the product and runs in any tool or in CI. The skills expose it to coding agents: the plugin answers to 
> L6:  Intent-first development: settle what you want before the code, hand the work between Claude, Codex, Grok and any o

## 星数曲线

```mermaid
xychart-beta
    title "anton-abyzov/specweave 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-25"]
    y-axis "stars" 172 --> 181
    line [173, 175, 176, 177, 178, 179, 180, 179, 180, 179, 179]
```

2026-11-26 173 → 2026-12-25 179（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d80b4d05c1d4` · [字段定义](../../DATASET.md)*
