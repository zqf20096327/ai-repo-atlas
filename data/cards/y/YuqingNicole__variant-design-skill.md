# YuqingNicole/variant-design-skill

⭐ 51 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/YuqingNicole/variant-design-skill) · [官网](https://variantdesign.xyz) · 个人维护 · 中文 README

**给 Codex/Claude Code 的设计技能：一份简报生成三个可比方向**

一个面向 Codex 与 Claude Code 的 agent skill，读取设计简报后在用户项目内生成三个共享任务与数据、各含取舍说明的 A/B/C 设计方向。提供三种模式：Generate（场景检测、设计系统参考、质量门禁、React/.tsx 或零依赖 HTML 输出）、UX Review（基于 Nielsen Norman Group 研究的 13 类可用性评审）、Analyze（扫描现有代码提取 design tokens 并生成迁移计划）。支持快照回滚、集成基线校验与 DTCG tokens 导出；安装时要求完整保留仓库目录，依赖 Git 与 Node.js 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单份简报生成三个带取舍说明的可比设计方向
- UX Review 模式含 13 类评审：启发式、认知负荷、暗黑模式扫描、WCAG 2.1 AA 等
- Analyze 模式扫描 HTML/CSS/JSX/Vue/Svelte 提取 design tokens 并生成迁移计划
- 每次替换前做快照，支持 pick/apply ds/undo 流程并导出 DTCG tokens

## 适用场景

- 在现有项目里快速产出多个 UI 方案做对比选型
- 对现有站点做样式一致性与可访问性审计
- 从选定方向派生完整设计系统并导出 tokens 给 Figma

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: > Open-source agent skill for Codex and Claude Code that turns one design brief into three complete, comparable dire
> L35: 1. **Detects your scenario** — dashboard, SaaS landing page, editorial, e-commerce, mobile app, creative tool, educ
> L88: Install the **complete repository**, preserving `SKILL.md`, `skills/`, `references/`, `scripts/`, `assets/`, and `V

## 星数曲线

```mermaid
xychart-beta
    title "YuqingNicole/variant-design-skill 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-30", "2026-12-31"]
    y-axis "stars" 48 --> 52
    line [49, 50, 51, 51]
```

2026-12-02 49 → 2026-12-31 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `71e92e4aafe6` · [字段定义](../../DATASET.md)*
