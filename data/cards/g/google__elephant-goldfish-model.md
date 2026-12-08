# google/elephant-goldfish-model

⭐ 25,492 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/google/elephant-goldfish-model) · [官网](https://egm.dev) · 组织维护

**为 AI 编码助手提供设计起草与无上下文评审工作流的插件**

EGM 是一个开源 AI 助手插件，围绕软件规格设计组织工作流："Elephant" 角色持有项目上下文并起草规格文档，"Goldfish" 评审者在不含先前对话的新子代理上下文中检查草稿与引用的源码，以暴露未言明的假设与盲点，架构权衡与最终批准由用户完成。内置 Brainstorm/Draft/Resolve/Review/Drift report 等技能，可单独使用或按完整流程执行。评审要求代理能创建全新子代理上下文，否则停止；安装方式覆盖 Antigravity、Claude Code 与 Codex 的插件市场命令。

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

- Elephant 起草 + Goldfish 无上下文评审的双角色机制
- Review 分五阶段运行，每阶段输出报告文件并等待用户决定
- Drift report 将入库文档与当前源码逐份比对生成差异报告
- 提供 Bootstrap、Lite 等 8 个可独立调用的技能

## 适用场景

- 在编码代理中对现有设计文档、README 或 PR 计划做代码对照评审
- 从想法出发经头脑风暴、起草、评审产出软件规格
- 批量检查文档与代码库之间的漂移

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: Develop ideas with context and review documents with fresh eyes. EGM is an open-source plugin for AI assistants.
> L12: **Elephant** holds your project context and drafts the specification. **Goldfish** reviewers examine the draft and 
> L119: Goldfish reviews require fresh subagent contexts. If your agent cannot create them, EGM stops the review. A review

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `44619492f9f7` · [字段定义](../../DATASET.md)*
