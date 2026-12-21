# quimorpheus/alphamorph-1.0

⭐ 78 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/quimorpheus/alphamorph-1.0) · [官网](https://alphamorph.si/) · 组织维护

**开源进化人工脑研究仓库：可复现的电路脑与进化机制**

AlphaMorph 的开源主仓库，构建一个由九个脑启发回路（丘脑、前额叶、海马、杏仁核、基底节 Go/No-Go、ACC、小脑、多巴胺）组成的决策系统，回路连接与参数编码在可哈希校验的基因组中，通过有界进化搜索变异与基于统计证据规则的晋升。决策引擎为整数运算、确定性、无前视；仓库内仅在合成数据上运行，无网络、无凭据。附 E0–E15 研究实验、哈希链账本与完整性校验工具，以及 OpenEnv SHIFT 任务接口供外部 agent 接入。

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

- 九个命名脑回路在整数运算下确定性结算决策
- 基因组编码连接图/注意力/阈值/记忆参数，支持有界拓扑变异
- 哈希链账本、record-and-replay、决策轨迹等完整性工具
- 标准库实现：无网络、无数据库、无 GPU

## 适用场景

- 在合成数据上复现电路脑决策与进化实验
- 检验已发布实验结果与账本哈希的完整性
- 通过 OpenEnv 环境让自有 agent 对比已发布回路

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
    x-axis ["2026-12-12", "2026-12-21"]
    y-axis "stars" 77 --> 79
    line [78, 78]
```

2026-12-12 78 → 2026-12-21 78（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 low · 依据 README sha `4d6d8b20e2c2` · [字段定义](../../DATASET.md)*
