# google/elephant-goldfish-model

⭐ 26,661 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/google/elephant-goldfish-model) · [官网](https://egm.dev) · 组织维护

**AI 助手的软件设计与评审插件：用新上下文审出盲点**

面向 AI 编码助手的开源插件，内置 Elephant/Goldfish 双角色工作流：Elephant 持有项目上下文并起草规格说明，Goldfish 评审者在不含先前对话的全新子代理上下文中检查草稿与引用源码，暴露未陈述的假设与盲点；用户负责权衡决策并批准规格。提供 brainstorm/draft/review/bootstrap/drift report 等独立技能，评审分阶段输出报告文件。要求宿主能创建全新子代理上下文，否则中止评审；评审不替代代码评审与测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Goldfish 评审者在无先前对话的全新子代理上下文中检查草稿
- 评审分阶段写出报告文件，由用户决定是否继续
- 提供 8 种可单独使用的技能（brainstorm/draft/review/bootstrap 等）
- drift report 将入库文档与当前源码对比生成差异报告

## 适用场景

- 对现有设计文档或 PR 计划做基于代码的评审
- 从零起草功能规格并分节确认
- 检查设计文档与代码实现的漂移

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Develop ideas with context and review documents with fresh eyes. EGM is an open-source plugin for AI assistants.
> L13: **Elephant** holds your project context and drafts the specification. **Goldfish** reviewers examine the draft and 
> L126:  Goldfish The document and its referenced source material, without the earlier conversation Find missing assumptio

## 星数曲线

```mermaid
xychart-beta
    title "google/elephant-goldfish-model 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 17762 --> 27470
    line [18571, 19071, 19664, 20360, 20782, 21122, 21420, 21665, 21901, 22129, 22437, 23022, 23209, 23380, 23645, 23983, 24251, 24508, 24696, 24956, 25259, 25492, 25898, 26452, 26661]
```

2026-11-13 18,571 → 2026-12-12 26,661（+8,090）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `38b489dfd2b9` · [字段定义](../../DATASET.md)*
