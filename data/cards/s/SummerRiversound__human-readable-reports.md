# SummerRiversound/human-readable-reports

⭐ 22 · MIT · 推送 2026-12-21 · [GitHub](https://github.com/SummerRiversound/human-readable-reports) · 个人维护

**供 coding agent 使用的技术报告可读性改写规则集**

一个面向编程 agent 的 Skill，包含 14 条技术报告写作规则与配套 SKILL.md 清单，用于将 agent 默认输出的术语堆砌、file:line 堆叠、电报式要点改写为面向人类读者的文档。规则覆盖读者定位、结论先行、术语解释、证据后置、去除填充语、共享文档格式一致性等。examples/ 提供 CI 测试报告的前后对照样例；明确界定不适用于 agent 逐步执行的规格与计划文档。以 MIT 许可发布。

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

- 14 条写作规则与 SKILL.md 中的完整清单及检查表
- examples/ 提供 flaky CI 报告的前后改写对照
- 界定「何时不用」边界：不适合 agent 执行用的 spec/plan 文档
- 提供多语言 README（含简体/繁体中文）

## 适用场景

- 让 coding agent 输出的分析报告更易被团队成员阅读
- 统一团队共享文档的格式与语气规范
- 作为写作规范参考约束 agent 生成人类向文档

## 场景标签

`AI 写作` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L46: Full rules, checklist, and the "when NOT to use it" boundary are in `SKILL.md`.
> L5: **Your coding agent writes reports that are technically correct and unreadable.** Walls of jargon, `file:line` dumps

## 星数曲线

```mermaid
xychart-beta
    title "SummerRiversound/human-readable-reports 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-09", "2026-12-18", "2026-12-25"]
    y-axis "stars" 14 --> 23
    line [15, 16, 17, 18, 22]
```

2026-11-26 15 → 2026-12-25 22（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `6a91ebbdaf89` · [字段定义](../../DATASET.md)*
