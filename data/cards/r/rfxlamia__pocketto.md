# rfxlamia/pocketto

⭐ 10 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/rfxlamia/pocketto) · [官网](https://pocketto.rfxlamia.xyz) · 个人维护

**面向 AI 编码 agent 的结构化工作流技能集（16 个技能）**

以可安装技能形式为编码 agent 提供结构化开发流程：从想法到代码经过 pitching→grinding→planning→structuring→development→closing 六阶段流水线，另有 bug-hunting、hotfix、brand-design、pocket-education 等 10 个独立技能。核心机制包括计划先行（规格+验收标准+TDD 计划）、带契约的子 agent 委派（Pocket Packet：目标/验证/停止条件）与收尾门禁。本地优先的 Core 不调用 gh，GitHub 同步由可选的 Enterprise 适配层承接。需 Node 环境，经 Skills CLI 或 Claude Code/Pi 原生路径安装。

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

- 16 个技能覆盖六阶段流水线与独立用途
- Pocket Packet 契约式子 agent 委派（无 packet 不 spawn）
- Core 本地优先，不调用 gh；Enterprise 适配层可选
- 支持安装到 60+ agent 目标（CLI 支持）

## 适用场景

- 让 Claude Code 等编码 agent 按阶段流程完成完整功能开发
- 对 GitHub issue 做分块热修复并逐块审计验证
- 在学编码时用教育模式让 agent 出题、审查和指导

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **Structured AI coding workflows, installable as skills for supported AI agents.**
> L19: 16 skills across a local-first Core and an optional Enterprise adapter. Use Core for the full pipeline or standalon

## 星数曲线

```mermaid
xychart-beta
    title "rfxlamia/pocketto 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-17 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `83578d4d90e2` · [字段定义](../../DATASET.md)*
