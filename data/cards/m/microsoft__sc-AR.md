# microsoft/sc-AR

⭐ 14 · Jupyter Notebook · MIT · 推送 2026-11-21 · [GitHub](https://github.com/microsoft/sc-AR) · 组织维护

**单细胞转录组不平衡数据训练的自适应重采样方法代码库**

配套论文的代码库，实现在不平衡单细胞数据集上训练机器学习模型的自适应重采样（AR）方法：训练时基于学习到的潜在结构在线计算每个样本的重采样权重。覆盖 scGen 与 scVI 两条实验线，任务包括基因表达重建、细胞类型分类与扰动响应预测；提供 conda 环境配置、bash 驱动脚本按阶段运行实验，数据与模型检查点托管在 Zenodo。AR 模块可独立调用，嵌入用户自己的训练流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在线自适应重采样：按潜在结构为每个训练样本生成重采样权重
- 支持四种聚合函数：最大值、均值、几何均值、k 近邻（含消融 notebook）
- 提供 scGen/scVI 实验的 bash 驱动脚本与 SLURM 提交脚本
- 数据集、运行设置与模型检查点托管于 Zenodo

## 适用场景

- 复现论文中单细胞数据集上的重采样对比实验
- 在自己的单细胞模型训练管线中引入 AR 重采样权重
- 用大规模基础模型嵌入预先计算权重以调整下游训练数据分布

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: This repository contains the code that accompanies our paper, "Adaptive resampling for improved machine learning in 
> L6: While machine learning models trained on single-cell transcriptomics data have shown great promise in providing biol
> L85: To use AR in your own pipeline, pass the latent projections of all training samples to `calculate_resampling_weight

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/sc-AR 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `956bf549d372` · [字段定义](../../DATASET.md)*
