# agentscope-ai/QwenPaw-Data

⭐ 213 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/agentscope-ai/QwenPaw-Data) · 组织维护 · 中文 README

**企业数据团队的自然语言数据分析 Agent 系统**

面向企业数据分析场景的 agentic 数据系统，围绕事实、方法、执行三个维度组织，由四个子系统构成：DataBridge（元数据/知识/用户三类图谱与语义层）、Skill-Hub（可复用分析技能与规划）、Host（DAG 执行、工具调用、人在回路控制、工件注册与恢复）和 User Attention Loop（Self-Judge 自评与反馈蒸馏）。通过浏览器 Console、CLI、Headless HTTP+SSE 引擎等方式访问，本地安装无需登录与用户账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DataBridge 以元数据图谱、知识图谱、用户图谱承载业务语义与血缘
- Host 将技能规格物化为 DAG 执行图，支持并行调度与人工介入
- Skill-Hub 提供从任务路由到异常检测、下钻、归因等原子分析技能
- User Attention Loop 将用户反馈与执行轨迹转化为对子系统的分级更新

## 适用场景

- 监控 DAU/收入/转化等核心指标并定位异动原因
- 用自然语言发起多维度下钻与贡献归因的深度分析
- 从数据检索到报告生成产出月度/季度业务报告
- 挖掘对话与行为日志理解用户意图演变

## 场景标签

`数据分析` `知识图谱` · 领域:效率与自动化

## 证据(README 行号)

> L11: **QwenPaw-Data is an agentic data system built for enterprise data analysis.**
> L17: QwenPaw-Data organizes its system design around three core dimensions: **facts**, **methodology**, and **execution*
> L65: |**Host**|Execution control|Task planning and state, agent orchestration, tool invocation, human-in-the-loop contro

## 星数曲线

```mermaid
xychart-beta
    title "agentscope-ai/QwenPaw-Data 星数(近 19 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 168 --> 217
    line [186, 172, 192, 193, 195, 196, 197, 198, 201, 202, 204, 205, 206, 207, 208, 210, 211, 212, 213]
```

2026-11-02 186 → 2026-12-05 213（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f8e62a9a6b34` · [字段定义](../../DATASET.md)*
