# grainulation/grainulator

⭐ 89 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/grainulation/grainulator) · [官网](https://grainulator.dev) · 组织维护

**为 AI 代理的模型辅助工作提供证据记录与核验的 CLI/插件**

Grainulator 为模型辅助的研究与工程任务提供流程化工具：以本地账本记录类型化声明、来源、证据层级与出处，随任务在不同模型和会话间携带；检测冲突与弱支持信号，并将后续行动分为代理可自动继续与需用户决策两类清单。通过插件配合 Claude Code 与 Codex 使用，另提供 CLI 和 MCP 接口供其他代理接入，支持离线演示与可配置验证命令循环。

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

- 本地证据账本：类型化声明、来源与证据层级随任务跨模型/会话保留
- 冲突检测、弱支持信号与明确缺口清单
- 通过插件、CLI 与 MCP 三种途径接入代理
- 托管验证命令循环，支持离线无凭证演示

## 适用场景

- 让编码代理在执行迁移等任务时记录并核验证据
- 跨多个模型会话延续同一研究任务上下文
- 对代理产出进行冲突与弱支持检查并保留可审计记录

## 场景标签

 · 领域:开发者工具/AI 代理工作流

## 证据(README 行号)

> L5:  Evidence and verification for the model you already use.
> L27: Good models still need a way to keep track of evidence, revisit assumptions, and verify their work. Grainulator giv
> L37: Grainulator works with Claude Code and Codex through plugins. It also provides a command-line tool and an MCP conne

## 星数曲线

```mermaid
xychart-beta
    title "grainulation/grainulator 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-09", "2026-12-21", "2026-12-24"]
    y-axis "stars" 85 --> 90
    line [86, 87, 88, 89, 89]
```

2026-11-25 86 → 2026-12-24 89（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2eae46c3f14d` · [字段定义](../../DATASET.md)*
