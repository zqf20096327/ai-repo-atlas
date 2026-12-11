# aimacode/aima-julia

⭐ 129 · Julia · MIT · 推送 2026-12-02 · [GitHub](https://github.com/aimacode/aima-julia) · [官网](https://aima.cs.berkeley.edu/) · 组织维护

**AIMA 教材算法的 Julia 实现库，供学习者运行验证**

《Artificial Intelligence: A Modern Approach》一书中算法的 Julia 实现包（`aima`），按教材章节顺序组织，覆盖智能体、搜索、博弈、CSP、逻辑、规划、概率推理、马尔可夫决策过程等约两百个算法，每个条目附教材图号/章节号与测试脚本，并链接 aima-pseudocode 伪代码。需从包含 aima-data 子模块的克隆安装，测试读取子模块数据集；另提供 5 个 Jupyter notebook 并可在 Binder 在线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按教材第 4 版章节索引的算法表，条目关联伪代码仓库与测试脚本
- 覆盖搜索、博弈（MCTS/α-β）、CSP、逻辑定理证明、规划、概率推理、MDP 等领域
- 附带 5 个 Jupyter notebook，可在 Binder 在线运行
- 安装需包含 aima-data 子模块的 git clone，Pkg.add 不适用

## 适用场景

- 按教材章节边学边运行对应的算法实现
- 运行 Pkg.test 验证搜索/CSP/逻辑等算法的正确性
- 通过 notebook 交互式理解概率推理与规划算法

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Julia code for the book *Artificial Intelligence: A Modern Approach*.
> L28: The table has one row per algorithm, in the order of the book, and the same rows in all the aimacode repositories. 

## 星数曲线

```mermaid
xychart-beta
    title "aimacode/aima-julia 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-11"]
    y-axis "stars" 128 --> 130
    line [129, 129]
```

2026-11-30 129 → 2026-12-11 129（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `351851f193eb` · [字段定义](../../DATASET.md)*
