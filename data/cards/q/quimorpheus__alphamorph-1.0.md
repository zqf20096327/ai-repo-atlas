# quimorpheus/alphamorph-1.0

⭐ 78 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/quimorpheus/alphamorph-1.0) · [官网](https://alphamorph.si/) · 组织维护

**开源人工大脑研究项目：进化电路决策系统与可复现实验**

AlphaMorph 是一个演化式人工大脑的开源仓库：由丘脑、海马、杏仁核等九个脑启发电路组成的确定性决策引擎，连接与参数编码在可哈希验证的基因组中，通过有界变异与统计证据规则做进化选择。仓库仅用 CPython 标准库运行，无网络、无数据库、无 GPU，所有实验均在合成数据上进行，并附带哈希链账本、决策追踪、干预与重放等完整性工具。它同时发布 AlphaMorph Research 系列研究实验（E0–E15），并明确声明不含真实市场交易性能。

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

- 九个命名脑电路以整数运算确定性结算决策
- 基因组编码连接图/阈值/记忆参数，支持有界变异与拓扑编辑
- 仅用标准库运行，无需安装依赖或 GPU
- 提供哈希链账本验证、决策追踪与确定性记录重放

## 适用场景

- 研究脑启发认知架构与进化计算的实现细节
- 运行合成数据上的决策追踪与单机制干预实验
- 验证已发布实验结果的哈希与账本完整性
- 通过 OpenEnv 环境接入自己的 agent 做 SHIFT 任务对比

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
    x-axis ["2026-12-12", "2026-12-18"]
    y-axis "stars" 77 --> 79
    line [78, 78]
```

2026-12-12 78 → 2026-12-18 78（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `e62536d7e0e7` · [字段定义](../../DATASET.md)*
