# quimorpheus/alphamorph-1.0

⭐ 78 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/quimorpheus/alphamorph-1.0) · [官网](https://alphamorph.si/) · 个人维护

**面向研究者的进化人工脑开源架构与可复现实验集**

AlphaMorph 是一个进化式人工脑项目的开源仓库：由 9 个脑启发电路（丘脑、前额叶、海马、杏仁核、基底节 Go/No-Go、ACC、小脑、多巴胺）组成的决策系统，其连接与参数编码为可哈希的基因组，通过有界进化搜索变异与基于统计证据规则的选择进行迭代。仓库内所有实验仅在合成数据上运行，无网络、无凭据、无交易；提供决策追踪、干预、确定性录制回放与哈希链账本等可复现性工具。需 CPython 3.9+，仅用标准库，无需安装依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个具名脑电路以整数运算确定性结算决策
- 基因组编码连接图/阈值/记忆参数，支持有界变异与拓扑编辑
- 哈希链账本、录制回放与发布校验等完整性工具
- SHIFT 任务以 OpenEnv 环境暴露，供接入自有 agent

## 适用场景

- 在合成环境复现与检验进化决策系统的实验结果
- 接入自己的 agent 在 SHIFT 任务上对比三个电路
- 研究神经演化与认知架构的可复现方法论

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L6: AlphaMorph is building an evolving artificial brain: a decision system assembled from brain-inspired circuits, whose
> L17: The question behind AlphaMorph is whether an artificial system can improve its own decision architecture (which cir
> L68: Requirements: CPython 3.9 or later. Standard library only: no network, no credentials, no database, no GPU.

## 星数曲线

```mermaid
xychart-beta
    title "quimorpheus/alphamorph-1.0 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-19"]
    y-axis "stars" 77 --> 79
    line [78, 78]
```

2026-12-12 78 → 2026-12-19 78（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `43aa41158c45` · [字段定义](../../DATASET.md)*
