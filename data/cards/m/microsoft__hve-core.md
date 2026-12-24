# microsoft/hve-core

⭐ 1,706 · PowerShell · MIT · 推送 2026-12-23 · [GitHub](https://github.com/microsoft/hve-core) · 组织维护

**为开发团队提供的 GitHub Copilot 工程 skills 插件集**

一组以插件形式分发的 Copilot 组件（instructions、prompts、agents、skills），按 plugins/ 目录组织为 hve-core 全量包及 hve-base、hve-delivery、hve-planning、hve-trust-and-safety 等聚焦插件，用于在 GitHub Copilot 中起草需求、规划变更、执行威胁建模、可访问性审计、代码评审、PR 与文档工作流。安装途径包括 Copilot CLI marketplace 命令、Copilot App、VS Code 插件面板与 VS Code Marketplace 扩展；README 提示其变更较快，源码安装无 release attestation。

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

- 按域拆分的插件体系：hve-base/delivery/planning/trust-and-safety 及可选 hve-experimentation
- RPI 工作流（Plan→Implement→Review→Follow-up）与 Code Review、Session Log 画布
- 示例覆盖 PRD 起草、ADR 编写、STRIDE 威胁建模、WCAG 审计、issue 分解等 skills
- 支持 Copilot CLI、Copilot App、VS Code 与 VS Code 扩展四种安装途径

## 适用场景

- 团队在 Copilot 中按统一标准起草需求与架构决策
- 对代码分支执行安全、隐私、可访问性检查工作流
- 用 /rpi 以 Plan-first 方式推进多步工程变更
- 通过 settings.json 向团队统一分发同一组插件

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: Use HVE Core in GitHub Copilot to draft requirements, plan changes, and review the results against your team's stan
> L33: On `main`, HVE Core groups capabilities into focused plugins under `plugins/` so teams can install the full `hve-co

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/hve-core 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1622 --> 1713
    line [1629, 1643, 1644, 1646, 1648, 1650, 1652, 1655, 1660, 1661, 1663, 1668, 1675, 1677, 1679, 1682, 1686, 1694, 1699, 1701, 1703, 1704, 1706]
```

2026-11-25 1,629 → 2026-12-24 1,706（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `01b6b02621c6` · [字段定义](../../DATASET.md)*
