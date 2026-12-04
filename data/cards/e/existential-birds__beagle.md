# existential-birds/beagle

⭐ 92 · Shell · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/existential-birds/beagle) · [官网](https://existentialbirds.com) · 个人维护

**面向编码 agent 的 84 个框架感知技能库：代码审查/文档/测试规划**

Beagle 是一个策展的 Agent Skills 仓库，提供 84 个框架感知的技能，覆盖代码审查、规划、文档、测试与架构分析，支持 Python、Go、Rust、Elixir、React/TypeScript 和 iOS/Swift。技能以 skills/<skill-name>/SKILL.md 扁平目录组织，兼容 Claude Code、Codex 等支持 Agent Skills 的编码 agent，agent 自动发现加载，也可按名调用。通过 npx skills CLI 安装。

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

- 84 个技能按 10 个领域组织（审查/规划/文档/测试/六大技术栈）
- 技能为 SKILL.md 格式，安装后 agent 自动发现或按名调用
- 覆盖 LLM 产物清理、AI 写作检测与人性化、LLM-as-judge 等工作流
- 包含 TDD 规划、ADR 撰写、Fowler 重构目录等分析与规划技能

## 适用场景

- 给编码 agent 添加 Python/Go/Rust 等语言的代码审查技能
- 为 PR 生成端到端 YAML 测试计划并执行
- 审计与改进项目文档质量
- 检测 AI 生成的写作并做人性化改写

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Beagle is a curated Agent Skills repository with **84** framework-aware code review, planning, documentation, testin
> L11: Install for any compatible agent with `npx skills add existential-birds/beagle`. Once installed, your agent loads t

## 星数曲线

```mermaid
xychart-beta
    title "existential-birds/beagle 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-21", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04"]
    y-axis "stars" 83 --> 93
    line [85, 84, 86, 87, 88, 89, 90, 91, 92, 92]
```

2026-11-01 85 → 2026-12-04 92（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `86584ee2e587` · [字段定义](../../DATASET.md)*
