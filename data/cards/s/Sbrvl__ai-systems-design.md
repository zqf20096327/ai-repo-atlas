# Sbrvl/ai-systems-design

⭐ 3 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Sbrvl/ai-systems-design) · 个人维护

**帮顾问把需求/创意变成带成本估算的 AI 系统设计简报的 Claude Code 插件**

一个以提示文本构成核心的 Claude Code 插件，面向为客户设计 AI 系统的从业者：从职位/招标/客户简报生成分析与成本线、把客户通话记录转成架构与跟进要点、压力测试想法并给出 BUILD/PILOT/SHELVE 判定、以八个顾问原型两轮评审提案，并基于价格表估算月度运行成本。核心插件即完整可用，可选附加技能包（思考、营销、Miro 图、网页检索）增强各环节，每个环节带内联回退。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四个核心技能管线：job-post、client-call、novel-idea、ask-the-board
- 基于日期价格表输出低/预期/高三档月度成本估算
- 附加技能包可选安装，核心管线自带内联回退
- markdown 作品集记录与检索已构建/已提案系统

## 适用场景

- 拿到 RFP 或职位描述后快速产出投标分析与成本报价
- 客户通话后整理出真实问题、架构与异议清单
- 对自己想法做压力测试并获得 7 天行动方案

## 场景标签

 · 领域:AI 工程/咨询辅助工具

## 证据(README 行号)

> L3: A Claude Code plugin for designing AI systems for clients: scope a bid, debrief a client
> L23: |`/ai-systems-design:job-post`|Turns a job or work posting, RFP or client brief into a short analysis, a cost line 

## 星数曲线

```mermaid
xychart-beta
    title "Sbrvl/ai-systems-design 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `da233c574412` · [字段定义](../../DATASET.md)*
