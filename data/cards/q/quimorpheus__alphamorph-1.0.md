# quimorpheus/alphamorph-1.0

⭐ 8 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/quimorpheus/alphamorph-1.0) · [官网](https://alphamorph.si/) · 个人维护

**进化人工脑研究代码库：电路化决策系统+可复现实验**

该仓库是 AlphaMorph 项目（进化人工脑）的开源部分：由九个脑启发回路（丘脑、前额叶、海马体、杏仁核、基底节、ACC、小脑、多巴胺）组成的确定性决策引擎，基因组编码连接图与参数，通过有界变异和统计证据规则做进化选择；并附带记忆与奖励预测误差学习、哈希账本、记录重放等完整性工具。仓库内仅在合成数据上运行，无网络访问与真实交易；同时发布 AlphaMorph Research 的 E0–E15 系列研究（含阴性结果）。需 CPython 3.9+，仅标准库，无需安装。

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

- 九个命名脑回路以整数运算确定性结算决策
- 基因组编码连接图、注意力、阈值与记忆参数，支持有界拓扑变异
- 哈希链账本、记录重放与决策追溯等可复现性工具
- 发布 E0–E15 研究记录，含阴性/不完整结果

## 适用场景

- 在合成数据上运行与追溯脑回路的决策过程
- 研究神经进化与基于证据规则的候选选择机制
- 将 E11 SHIFT 任务作为 OpenEnv 环境接入自己的 agent

## 场景标签

`科研工具` `Agent 框架` `模型训练` · 领域:Agent 开发

## 证据(README 行号)

> L6: AlphaMorph is building an evolving artificial brain: a decision system assembled from brain-inspired circuits, whose
> L20: - **A circuit brain.** Nine named circuits (thalamus, prefrontal, hippocampus, amygdala, basal-ganglia Go and No-Go
> L68: Requirements: CPython 3.9 or later. Standard library only: no network, no credentials, no database, no GPU.

## 星数曲线

```mermaid
xychart-beta
    title "quimorpheus/alphamorph-1.0 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1 --> 85
    line [78, 71, 8]
```

2026-12-12 78 → 2026-12-24 8（-70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `57cae79deebd` · [字段定义](../../DATASET.md)*
