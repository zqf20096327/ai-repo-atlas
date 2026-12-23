# nmayp/onism

⭐ 6 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/nmayp/onism) · [官网](https://onism.online/quickstart/) · 个人维护

**分析本地 AI 聊天日志，判断任务该跑本地模型还是付费模型**

读取 AI 应用已保存的聊天日志，离线分析每类任务的成本与去向：维持现模型、迁移到本机模型还是混合，并给出节省金额或不变更的理由。按计费方式（按 token / 包月）分别估算；建议迁移时给出 check-quality 命令，用用户自己的请求实测候选模型，以实测替代公开基准估计。含标签分类精度限制说明，beta 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 离线读取本地日志，输出按任务类型的成本与迁移建议
- check-quality 用用户自己的请求实测候选本地模型
- 按 --metered / --monthly 分别估算节省与套餐容量
- condense 支持 agent 混合方案：长工具输出交给小模型摘要

## 适用场景

- 按 token 付费时评估哪些请求迁到本地模型省钱
- 决策是否购买或租用 GPU 前，核算成本是否划算
- 包月用户评估套餐容量与降档可行性
- 为编码 agent 搭建付费模型+本地小模型的混合摘要方案

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: Onism reads the history your AI apps already keep and tells you, for each kind of work:
> L13: - what it costs you now,
> L25: pip install onism
> L109: onism setup-helper --helper MODEL           # prints the steps; reads and writes no file

## 星数曲线

```mermaid
xychart-beta
    title "nmayp/onism 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-23"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-19 6 → 2026-12-23 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `475b5af80d79` · [字段定义](../../DATASET.md)*
