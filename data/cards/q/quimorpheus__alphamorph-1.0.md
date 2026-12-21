# quimorpheus/alphamorph-1.0

⭐ 78 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/quimorpheus/alphamorph-1.0) · [官网](https://alphamorph.si/) · 个人维护

**研究人员运行开源人工脑决策系统与可复现实验**

AlphaMorph 的开源仓库：构建一个由九个脑启发回路（丘脑、前额叶、海马、杏仁核等）组成的决策系统，连接与参数编码在可哈希验证的基因组中，通过有界进化搜索变异与选择。全部回路在整数算术上确定性结算决策，配套记忆、奖励预测误差学习、哈希链账本、记录重放与完整性校验工具。仅以 CPython 标准库运行在合成数据上，无网络、无凭据、无 GPU；明确声明不展示真实市场交易性能。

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

- 九个命名脑回路构成的确定性决策引擎，整数算术实现
- 基因组编码连接图/注意力/阈值/记忆参数，支持有界拓扑变异进化
- 哈希链账本、决策追踪、干预实验与记录-重放等完整性工具
- E0–E15 系列研究实验含负面与不确定结果，附验证脚本

## 适用场景

- 在合成任务上运行和复现脑启发决策系统的实验
- 研究进化计算与神经演化机制的实现细节
- 接入 SHIFT/OpenEnv 环境用自己的 agent 对比已发布回路

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L6: AlphaMorph is building an evolving artificial brain: a decision system assembled from brain-inspired circuits, whose
> L17: The question behind AlphaMorph is whether an artificial system can improve its own decision architecture (which cir
> L59: |Specialists|Three specialist inputs (awareness, timing, risk). In this repository they are deterministic stand-ins

## 星数曲线

```mermaid
xychart-beta
    title "quimorpheus/alphamorph-1.0 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-21"]
    y-axis "stars" 77 --> 79
    line [78, 78]
```

2026-12-12 78 → 2026-12-21 78（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `cfb1d81f79db` · [字段定义](../../DATASET.md)*
