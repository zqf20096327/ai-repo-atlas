# google/elephant-goldfish-model

⭐ 27,637 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/google/elephant-goldfish-model) · [官网](https://egm.dev) · 组织维护

**为 AI 编码代理提供设计起草与新鲜视角评审的插件**

EGM 是一个面向 AI 编码助手的开源插件，围绕软件规格设计流程组织工作流："Elephant" 角色持有项目上下文并起草规格文档，"Goldfish" 评审者在不携带此前对话的全新子代理上下文中检查草稿与引用的源码，用于暴露未言明的假设与盲点；用户负责权衡决策并批准规格。提供 brainstorm/draft/review/review-loop/drift-report/bootstrap/lite 等技能命令，评审分阶段输出报告文件。要求宿主能创建全新子代理，否则评审会中止；不替代代码评审或测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无先验对话的 "Goldfish" 新鲜评审者检查设计草稿与引用源码
- 评审分五阶段进行，各阶段输出报告文件并等待用户决策
- drift-report 逐份比对签入文档与当前源码并生成带日期的差异报告
- 支持 Antigravity、Claude Code、Codex、ChatGPT 等多种宿主安装

## 适用场景

- 在实现前让无上下文的评审代理检查我的设计文档中的假设缺口
- 用 /egm-brainstorm 和 /egm-draft 从想法逐步产出并批准规格
- 定期比对设计文档与代码库，找出文档漂移

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: Develop ideas with context and review documents with fresh eyes. EGM is an open-source plugin for AI assistants.
> L13: **Elephant** holds your project context and drafts the specification. **Goldfish** reviewers examine the draft and 
> L133: Goldfish reviews require fresh subagent contexts. If your agent cannot create them, EGM stops the review. A review

## 星数曲线

```mermaid
xychart-beta
    title "google/elephant-goldfish-model 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 20805 --> 28193
    line [21420, 21665, 21901, 22129, 22437, 23022, 23209, 23380, 23645, 23983, 24251, 24508, 24696, 24956, 25259, 25492, 25898, 26452, 26661, 26848, 26961, 27066, 27228, 27323, 27481, 27578]
```

2026-11-20 21,420 → 2026-12-19 27,578（+6,158）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `a494e6515a01` · [字段定义](../../DATASET.md)*
