# google/elephant-goldfish-model

⭐ 25,898 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/google/elephant-goldfish-model) · [官网](https://egm.dev) · 组织维护

**给编码 agent 的插件：让大象写设计、金鱼复审软件规格**

EGM 是面向 AI 编码助手的开源插件，内置一套设计文档工作流："Elephant"角色持有项目上下文并起草规格说明，"Goldfish"复审者在不携带此前对话的新子代理上下文中检查草稿与引用的源码，以暴露未言明的假设与盲点，用户负责权衡并批准规格。提供 brainstorm/draft/review/review-loop/bootstrap/drift-report/lite 七个可单独使用的技能，复审分阶段写报告文件并由用户决定是否继续。要求所用 agent 能创建全新子代理上下文，否则复审中止；不能替代代码评审与测试。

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

- Elephant 持上下文起草、Goldfish 以全新子代理上下文复审的双角色机制
- 七个独立技能：brainstorm/draft/review/review-loop/bootstrap/lite/drift report
- 复审分阶段产出报告文件（如 zoom_out_report.md），由用户决定是否继续
- drift report 将文档与当前源码差异写入带日期的报告

## 适用场景

- 在实现前用全新上下文的复审者检查设计文档中的盲点
- 把已有想法通过 brainstorm→draft 流程沉淀为规格说明
- 批量核对设计文档与当前代码的差异（drift）
- 为现有代码库生成或更新文档（bootstrap）

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: Develop ideas with context and review documents with fresh eyes. EGM is an open-source plugin for AI assistants.
> L12: **Elephant** holds your project context and drafts the specification. **Goldfish** reviewers examine the draft and 
> L128: Goldfish reviews require fresh subagent contexts. If your agent cannot create them, EGM stops the review. A review

## 星数曲线

```mermaid
xychart-beta
    title "google/elephant-goldfish-model 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 13703 --> 26563
    line [14774, 17111, 17609, 18120, 18571, 19071, 19664, 20360, 20782, 21122, 21420, 21665, 21901, 22129, 22437, 23022, 23209, 23380, 23645, 23983, 24251, 24508, 24696, 24956, 25259, 25492, 25492]
```

2026-11-08 14,774 → 2026-12-08 25,492（+10,718）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ef59cce56dbd` · [字段定义](../../DATASET.md)*
