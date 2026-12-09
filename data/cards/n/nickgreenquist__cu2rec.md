# nickgreenquist/cu2rec

⭐ 15 · Cuda · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/nickgreenquist/cu2rec) · 个人维护

**用 CUDA GPU 并行 SGD 训练推荐系统矩阵分解模型的库**

cu2rec 是一个基于 CUDA 的矩阵分解库，通过实现并行随机梯度下降在 GPU 上加速训练推荐系统模型。输入为 userId,itemId,rating 格式的 CSV，附 Python 预处理脚本完成 ID 映射与训练/测试集切分，支持 Movielens 与 Netflix 数据集。代码通过 make 编译，提供训练、预测推荐与测试命令，并可运行实验脚本输出运行时与误差指标；README 编译步骤面向 NYU 的 Prince/cuda2 集群。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CUDA 实现的并行 SGD 矩阵分解训练
- 附 ID 映射与数据集切分的 Python 预处理脚本
- 支持 Movielens、Netflix 数据集流程
- 提供训练、预测与测试的 make 命令

## 适用场景

- 在 GPU 上训练推荐系统的矩阵分解模型
- 为用户生成物品推荐预测
- 复现论文报告中的实验配置并对比运行时与误差指标

## 场景标签

`推荐系统` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L3: cu2rec is a Matrix Factorization library designed to accelerate training Recommender Systems models using GPUs in CU
> L27: The makefile compiles for compute capability 5.2. If you have a GPU that does not support that, please change it to

## 星数曲线

```mermaid
xychart-beta
    title "nickgreenquist/cu2rec 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-09"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-09 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `31cdea5b74b3` · [字段定义](../../DATASET.md)*
