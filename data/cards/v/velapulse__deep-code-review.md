# velapulse/deep-code-review

⭐ 25 · JavaScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/velapulse/deep-code-review) · [官网](https://github.com/Luo-root/deep-code-review) · 个人维护 · 中文 README

**给 Agent 用的证据驱动多维代码审查 skill**

一个面向 Agent Skills 规范的代码审查 skill：提供七维扫描（设计组合、方法契约、实现、文档、硬编码、重复、过度设计）、反驳一遍与规模扫描、按改动类型划分的必查 playbook，以及证伪闸门与六级证据阶梯约束报告措辞。分快模式（回归判定）与全量模式（设计体检）两档，无基线时支持模块体检。输出为七段式结构化报告，含维度覆盖表与 P0–P3 分级；附评测目录与合规校验脚本。适用于让具备 Agent Skills 加载能力的编码 Agent 对 PR、提交或指定模块做审查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七维扫描加反驳与规模扫描两遍机制
- 证伪闸门与六级证据阶梯约束结论措辞
- 按改动类型（批处理/迁移/API/并发/配置）的必查 playbook
- 七段式输出契约与维度覆盖表，附评测目录

## 适用场景

- 让 Agent 审查 PR 是否有回归、能不能合并
- 对指定模块做无基线的设计体检
- 按七维与自定义标准审查一次提交

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  证据驱动的多维代码审查 skill
> L13: > An evidence-driven, multi-dimensional code review skill. Seven review dimensions, falsification
> L116: 装好之后直接用——`SKILL.md` 的 frontmatter 只有 `name` 与 `description`，按 Agent Skills 的目录布局都能加载。

## 星数曲线

```mermaid
xychart-beta
    title "velapulse/deep-code-review 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-19"]
    y-axis "stars" 17 --> 28
    line [18, 22, 26, 27, 25, 25]
```

2026-12-05 18 → 2026-12-19 25（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5c088d022552` · [字段定义](../../DATASET.md)*
