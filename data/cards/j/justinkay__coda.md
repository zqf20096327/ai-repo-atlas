# justinkay/coda

⭐ 19 · Python · 推送 2026-11-16 · [GitHub](https://github.com/justinkay/coda) · 个人维护

**面向科研的主动模型选择方法 CODA 的官方实现**

CODA（ICCV 2025）的官方代码库：从候选模型池出发，利用模型间的共识与分歧指导标注获取，并用贝叶斯推断随数据累积更新对各候选模型的判断，最终找出适合给定数据分析任务的最佳模型。作者声明相比先前方法可减少 70% 以上的标注工作量。安装需先装 PyTorch（按 CUDA 或 CPU 选择版本），再克隆仓库 pip install -e .；附带 3.25GB 数据集下载脚本，以 CIFAR10-high 等任务的命令行实验方式运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 共识与分歧驱动的主动模型选择方法（ICCV 2025）
- 贝叶斯推断更新候选模型最优性信念
- 声明相比先前方法减少 70% 以上标注工作量
- 提供 CIFAR10-high 等任务的命令行实验入口

## 适用场景

- 有大量现成模型时为特定数据任务选择最佳模型
- 标注预算有限、希望减少人工标注量的模型选型实验
- 复现论文中的主动模型选择实验

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: The widespread availability of off-the-shelf machine learning models -- for instance, the more than 2M currently ava
> L7: We introduce CODA , a co nsensus- d riven method for a ctive model selection, to answer this question as efficiently
> L11:  CODA uses the consensus and disagreement between models in the candidate pool to guide

## 星数曲线

```mermaid
xychart-beta
    title "justinkay/coda 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-22 19 → 2026-12-21 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `25b7bcc7caeb` · [字段定义](../../DATASET.md)*
