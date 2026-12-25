# product-on-purpose/thinking-framework-skills

⭐ 34 · JavaScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/product-on-purpose/thinking-framework-skills) · [官网](https://product-on-purpose.github.io/thinking-framework-skills/) · 组织维护

**面向 AI agent 的思维方法技能库：66 个框架按证据分级**

将结构化思维传统（决策科学、系统思维、批判性思维等）打包为可组合的 agent 技能：66 个框架按 S/M/P/V/A/C/X 七级证据分级，每个技能输出具体工件（风险登记表、选项矩阵、论证图）而非文字建议，并标注不适用场景。通过 Claude Code 插件市场或开源 skills CLI 安装，供 Claude Code、Cursor、Copilot、Cline 等 agent 按名调用，如 /think-premortem；每个技能也可脱离 agent 手工执行。含 Framework Advisor 路由工具、4 个工具与 9 个组合配方。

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

- 66 个思维框架按七级证据分级，含'争议镜头'的 caveat-first 处理
- 每个技能产出具体工件（风险登记表、Thinking Plan 等）而非提示词
- Framework Advisor 根据情境描述推荐技能执行顺序
- 支持 Claude Code 插件安装与跨 agent（Cursor/Copilot/Cline）skills CLI

## 适用场景

- 决策前用 premortem 等技能生成带 kill criterion 的风险登记表
- 为当前情境让 Framework Advisor 生成 Thinking Plan
- 在不使用 agent 的情况下按模板手工运行思维流程

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An evidence-graded library of agent-executable thinking-method skills.**
> L5: Every method is reduced to its working mechanism, graded honestly on how strong its evidence actually is, and shippe
> L143: All 66 frameworks, by family. **Seven are contested lenses** (SWOT, ACH, Five Whys, Eisenhower/MoSCoW/Pareto, Comp

## 星数曲线

```mermaid
xychart-beta
    title "product-on-purpose/thinking-framework-skills 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-09", "2026-12-15", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 28 --> 35
    line [29, 30, 31, 32, 33, 34, 34]
```

2026-11-26 29 → 2026-12-25 34（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `06c5c94734dc` · [字段定义](../../DATASET.md)*
