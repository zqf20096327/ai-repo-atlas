# existential-birds/beagle

⭐ 92 · Shell · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/existential-birds/beagle) · [官网](https://existentialbirds.com) · 个人维护

**面向编码 agent 的 85 个框架感知开发技能仓库**

Beagle 是一个 Agent Skills 技能集合仓库，收录 85 个按 10 个领域组织的技能，覆盖代码评审、PR 反馈、文档审计、AI 痕迹检测、测试计划生成、架构分析与 git 工作流，支持 Python、Go、Rust、Elixir、React/TypeScript 与 iOS/Swift 等技术栈。技能以 skills/<name>/SKILL.md 扁平目录存放，通过 npx skills CLI 安装，兼容 Claude Code、Codex 等支持 Agent Skills 的 agent，安装后可自动发现或按名称调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 85 个技能按 10 个领域组织，覆盖 6 类语言/框架栈
- 通过 npx skills CLI 一条命令安装
- 技能以 SKILL.md 扁平目录存放，安装后自动发现或按名调用
- 包含 AI 写作检测、LLM 产物清理、LLM-as-judge 等 LLM 相关技能

## 适用场景

- 给 Claude Code/Codex 等编码 agent 添加代码评审与架构分析技能
- 生成端到端测试计划并执行
- 审计文档结构质量与检测 AI 生成写作痕迹
- 为重构与架构加固生成有证据支撑的待办清单

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Beagle is a curated Agent Skills repository with **85** framework-aware code review, planning, documentation, testin
> L28: Skills are stored in flat `skills/<skill-name>/SKILL.md` directories so repository paths match the installed `.agen

## 星数曲线

```mermaid
xychart-beta
    title "existential-birds/beagle 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-21", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-07"]
    y-axis "stars" 83 --> 93
    line [84, 86, 87, 88, 89, 90, 91, 92, 92]
```

2026-11-07 84 → 2026-12-07 92（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3f7667ec30c5` · [字段定义](../../DATASET.md)*
