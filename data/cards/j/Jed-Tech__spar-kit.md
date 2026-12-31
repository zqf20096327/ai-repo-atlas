# Jed-Tech/spar-kit

⭐ 16 · JavaScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/Jed-Tech/spar-kit) · [官网](https://jed-tech.github.io/spar-kit/) · 组织维护

**为 AI 编码 agent 提供规格驱动工作流与项目记忆的工作流层**

通过 npx 安装到仓库本地的轻量工作流层，将每次变更组织为 Specify→Plan→Act→Retain 四阶段循环：先澄清目标与约束，再生成计划，按计划实施并验证，最后把决策与已交付行为留存为项目记忆。提供 skills、agent 规则、工具推荐建议与 specs/ 目录结构，支持为 Codex、Claude Code、Cursor、Windsurf 等多种 agent 安装对应的仓库内布局，可叠加多个布局标志。不覆盖仓库已有的 skills、规则或 AGENTS.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段工作流：Specify/Plan/Act/Retain，含 spar-specify、spar-plan、spar-act、spar-retain 等技能
- specs/active 与 specs/completed 目录承载每次变更从意图到归档的全过程
- 多种 agent 布局安装：默认 AGENTS.md、--claude、--gemini、--cursor、--windsurf 等，可叠加
- spar-init 检查安装状态并给出适配仓库的工具建议

## 适用场景

- 让 AI agent 在仓库中按统一规格流程做变更，减少漂移
- 把已交付变更的决策沉淀为可复用的项目记忆
- 同一仓库为多种 AI 编码工具配置工作流技能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: SPAR-kit is a lightweight, spec-driven workflow for AI-assisted software development.
> L15: - `npx @spar-kit/install`
> L82: Reusable SPAR skills guide agents through Specify, Plan, Act, and Retain without needing

## 星数曲线

```mermaid
xychart-beta
    title "Jed-Tech/spar-kit 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 15 --> 18
    line [17, 16, 16]
```

2026-12-02 17 → 2026-12-31 16（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9966e2a70de9` · [字段定义](../../DATASET.md)*
