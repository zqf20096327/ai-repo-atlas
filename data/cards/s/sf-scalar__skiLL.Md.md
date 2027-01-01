# sf-scalar/skiLL.Md

⭐ 15 · Rust · MIT · 推送 2026-06-08 · [GitHub](https://github.com/sf-scalar/skiLL.Md) · 个人维护

**供 AI 编码助手按需注入的软件工程技能 Markdown 库**

以 MIT 许可开源的结构化 Markdown 模块集合：每个 SKILL.md 描述特定软件工程任务的用例条件、分步工作流、硬性约束、反模式与输出格式，并遵循统一 schema。使用方式包括在 AI 编辑器中 @ 引用技能文件、通过 registry.json 供自主 agent 查询加载、以及作为人类团队的 SOP/checklist。不包含模型或 IDE 专属逻辑，宣称跨多种助手可用。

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

- 每个技能包含用例条件、工作流、硬约束、反模式与输出格式五要素
- 遵循 schema/SKILL_SCHEMA.md 的统一结构
- registry.json 作为文件系统 API，按 category/tags 动态加载技能
- 同一技能可兼作人类 SOP、PR 审查清单与工程规范

## 适用场景

- 在 AI 编辑器生成代码前注入对应任务的技能清单
- 给自主 agent 提供 registry.json 以按任务动态读取技能
- 用作团队新人入职文档与 PR 审查清单

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: **skiLL.Md is a structured, open-source collection of reusable, self-contained Markdown modules designed to teach AI
> L31: A "Skill" is an executable, technology-agnostic mental checklist for a specific workflow, design pattern, or archit

## 星数曲线

```mermaid
xychart-beta
    title "sf-scalar/skiLL.Md 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-21", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 16
    line [10, 11, 13, 14, 15, 15]
```

2026-12-14 10 → 2027-01-01 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `016d1822ca81` · [字段定义](../../DATASET.md)*
