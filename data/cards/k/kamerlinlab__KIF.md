# kamerlinlab/KIF

⭐ 35 · Python · GPL-2.0 · 推送 2026-11-15 · [GitHub](https://github.com/kamerlinlab/KIF) · [官网](https://kamerlinlab.github.io/KIF/) · 组织维护

**识别调控蛋白质构象变化关键分子相互作用的 Python 包**

面向分子动力学模拟的 Python 分析包：读取用户 MD 轨迹，识别其中的非共价相互作用，并用机器学习、统计分析或网络分析方法为这些相互作用打分，衡量其与用户定义描述符（目标变量）的关联度，可将每相互作用得分汇总到残基层级；同时生成兼容 PyMOL 的可视化脚本与残基相关/距离矩阵用于图论分析。要求轨迹预先做周期性镜像处理；依赖 Python 3.12-3.14（3.15 因 catboost 与 MDAnalysis 尚不支持而被排除）。目标用户为计算生物/生物物理研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 MD 轨迹非共价相互作用进行重要性打分，支持连续或分类目标变量
- 生成 PyMOL 兼容可视化脚本与残基层级得分
- 提供残基相关与距离矩阵，支持图论网络分析（无需目标变量）
- 提供 5 个教程及 Colab 笔记本，含 PTP1B、KE07、PDZ3 案例

## 适用场景

- 分析酶催化过程中哪些残基相互作用与催化事件相关
- 按 RMSD 定义构象状态后筛选驱动构象变化的关键相互作用
- 构建蛋白质相互作用网络并研究别构效应

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16:  - Identify important non-covalent interactions that are associated with any conformational change you are interest
> L32: 3. Load your non-covalent interactions data and optionally generated target data into KIF and perform some combinat
> L39: - Python 3.15 is not supported as catboost and MDAnalysis (dependencies of KIF) do not yet support Python 3.15.

## 星数曲线

```mermaid
xychart-beta
    title "kamerlinlab/KIF 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-10 35 → 2026-12-09 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ee1b44179ffc` · [字段定义](../../DATASET.md)*
