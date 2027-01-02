# strands-agents/strands-decider

⭐ 1,409 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/strands-agents/strands-decider) · [官网](https://strandsagents.com/decider/) · 组织维护

**为 agentic 工作流提供快速决策的小型模型（选项选择与量表评分）**

Strands Decider 是一个'决策模型'（system one 类）：不做文本生成，而是在给定选项中选择、对 Yes/No 问题打分、按量表评分，每次输出带校准置信度。单次前向传播即可返回结果，无需生成过程；选项由请求传入，新增类别不需重新训练。提供 CLI 与 HTTP 服务两种使用方式，v2 含五个基于 Gemma 4 的模型（E2B 到 31B），读 32,768 token 上下文并支持图像输入；E2B 模型可在 24 GB GPU 或 CPU 上运行。面向用 Strands Agents SDK 构建 agentic 工作流、需要快速内部决策的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三类决策问题：choice（选项选择）、noul（Yes/No）、score（量表评分），可合并到单次请求
- 每个决策附校准置信度，短分类任务置信度 ≥0.9 时约 95% 正确
- 单次前向传播、无生成过程；选项来自请求，加类别无需重训练
- E2B 模型支持 CPU、24 GB GPU，Apple silicon 上可用 --device mlx

## 适用场景

- 在 agentic 工作流中快速分流问题（如分派给 billing/sales/retail 团队）
- 对文本做快速情感/紧急度打分并获得置信度
- 对文档图像做是/否判断（如签名栏是否填写）

## 场景标签

 · 领域:AI 模型/agentic 工作流决策

## 证据(README 行号)

> L26: Strands decider is one of a new class of **decision models**, or "system one" models. Unlike an
> L29: and traditional classification models: it is a general-purpose classification and scoring
> L32: agentic workflows built with the Strands Agents SDK.

## 星数曲线

```mermaid
xychart-beta
    title "strands-agents/strands-decider 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 1407 --> 1409
    line [1408, 1408]
```

2027-01-01 1,408 → 2027-01-02 1,408（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9f49f4988874` · [字段定义](../../DATASET.md)*
