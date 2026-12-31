# AutomationPanda/gherkin-guidelines-for-ai

⭐ 74 · MIT · 推送 2026-12-08 · [GitHub](https://github.com/AutomationPanda/gherkin-guidelines-for-ai) · 个人维护

**供 AI agents/specs 使用的 Gherkin 场景编写指南文件**

本仓库以单文件 gherkin-guidelines.md 的形式提供编写 Gherkin 场景的规范，内容为 Cucumber 兼容语法下的风格约定（文件命名、缩进、Rule 分组等），并说明可按需编辑选择替代风格。使用方式是人工阅读学习，或作为上下文文件提供给 Claude、Cursor、Codex、Copilot 等 AI coding agents，通过粘贴、规则、技能、context engineering 等方式集成，用于生成验收标准与测试场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Cucumber 兼容的 Gherkin 风格约定表，含可编辑的替代选项
- 支持粘贴上下文、规则、技能/子代理、context engineering 等多种集成方式
- 覆盖 BDD 自动化、测试规划、探索性测试、验收标准、spec-driven development 五类用法

## 适用场景

- 让 AI coding agent 按统一规范生成 *.feature 场景文件
- 为用户故事生成 Gherkin 格式的验收标准
- 用 Playwright 探索应用后把行为记录为 Gherkin 场景
- 在 spec-driven 开发流程中从规范生成产品代码与测试代码

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L4: provides guidelines for writing _good_ Gherkin scenarios.
> L6: Feed it as context to AI specs, agents, and skills to generate scenarios for acceptance criteria and test cases.
> L38: should be treated as a context file for AI coding agents like Claude, Cursor, Codex, or Copilot.

## 星数曲线

```mermaid
xychart-beta
    title "AutomationPanda/gherkin-guidelines-for-ai 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 64 --> 75
    line [65, 67, 68, 69, 70, 71, 72, 73, 74, 74]
```

2026-12-02 65 → 2026-12-31 74（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ec51395f1e04` · [字段定义](../../DATASET.md)*
