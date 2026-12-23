# existential-birds/beagle

⭐ 94 · Shell · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/existential-birds/beagle) · [官网](https://existentialbirds.com) · 组织维护

**面向编码 agent 的 86 个框架感知技能仓库**

Beagle 是一个 Agent Skills 技能仓库，收录 86 个框架感知的技能，覆盖代码评审、计划、文档、测试与架构分析，按 10 个领域组织，面向 Python、Go、Rust、Elixir、React/TypeScript 与 iOS/Swift。技能以 skills/<skill-name>/SKILL.md 扁平目录存放，通过 npx skills CLI 安装后由兼容的编码 agent（Claude Code、Codex 等）自动发现加载，也可按名称调用。可选依赖 agent-browser 供 run-test-plan 技能使用。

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

- 86 个技能按 10 个领域组织，覆盖 6 类技术栈
- SKILL.md 扁平目录结构，安装后 agent 自动发现或按名调用
- 包含代码评审、PR 反馈处理、测试计划生成、AI 写作检测、架构加固等工作流

## 适用场景

- 为 Claude Code/Codex 等编码 agent 添加多语言代码评审与测试规划技能
- 按名称调用特定技能，如 Python 后端评审或 Swift/iOS 审查
- 生成端到端 YAML 测试计划并执行至首个失败点

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: Beagle is a curated Agent Skills repository with **86** framework-aware code review, planning, documentation, testi
> L33: All 86 skills are organized into 10 domains in the full catalog:

## 星数曲线

```mermaid
xychart-beta
    title "existential-birds/beagle 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 88 --> 95
    line [89, 90, 91, 92, 93, 94, 94]
```

2026-11-24 89 → 2026-12-23 94（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6cf7edadf5b4` · [字段定义](../../DATASET.md)*
