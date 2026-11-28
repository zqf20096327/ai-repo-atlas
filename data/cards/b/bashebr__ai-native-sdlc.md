# bashebr/ai-native-sdlc

⭐ 100 · Python · MIT · 推送 2026-11-13 · [GitHub](https://github.com/bashebr/ai-native-sdlc) · 个人维护

**给编码代理团队用的 AI 原生 SDLC 工作流技能/插件**

一个可复用的工作流仓库，实现 Plan→Design→Build→Test→Deploy→Maintain 循环，以 Codex skill、Claude Code skill、Codex plugin 三种形态分发。每个阶段提交版本化产物供下一阶段读取，交接点设人工审批门，防护以确定性钩子（如 production-gate.sh 阻止未经授权的部署）运行，并提供确定性 agent org 循环、GitHub Actions 单回合调度、evals 与监控控制带。基于 Anthropic 的 AI-Native SDLC 手册，MIT 许可。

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

- 六阶段循环：每阶段产出版本化 artifact，人工审批门拦截生产发布
- Codex skill / Claude Code skill / Codex plugin 三种安装形态
- agent org 组织：orchestrator 路由、确定性 next/advance 循环、六种停止原因
- 提供 GitHub Actions 循环、CI evals、监控控制带与秘密扫描钩子

## 适用场景

- 让编码代理按统一流程从想法走到部署，且不越过生产门
- 团队把该仓库 fork 为组织级工作流基线并注入自有规范
- 在 GitHub Actions 中以单回合有界循环运行代理并开 PR 人工把关

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L9: - A **Codex skill** at `skills/ai-native-sdlc/`, installable into `~/.codex/skills`.
> L17: Writing code is no longer the bottleneck — agents produce it in hours. The bottleneck moved to the process around t
> L41: **Framework mapping.** The skill is framework-neutral: Claude Code calls repository memory CLAUDE.md and keeps skil

## 星数曲线

```mermaid
xychart-beta
    title "bashebr/ai-native-sdlc 星数(近 12 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-19", "2026-11-23", "2026-11-26", "2026-11-28"]
    y-axis "stars" 86 --> 101
    line [88, 89, 90, 91, 87, 94, 95, 96, 97, 98, 100, 100]
```

2026-10-26 88 → 2026-11-28 100（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `a00786a2de6c` · [字段定义](../../DATASET.md)*
