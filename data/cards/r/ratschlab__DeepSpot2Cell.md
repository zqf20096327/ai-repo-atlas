# ratschlab/DeepSpot2Cell

⭐ 23 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/ratschlab/DeepSpot2Cell) · [官网](https://www.biorxiv.org/content/10.1101/2025.09.23.678121v3) · 组织维护

**从 H&E 图像预测单细胞级空间转录组的研究工具**

DeepSpot2Cell 是一个基于 PyTorch 的深度学习模型实现，以斑点级（spot-level）基因表达作为监督信号，从 H&E 病理图像预测细胞级（虚拟单细胞）空间转录组。训练时输入分割掩码定义的细胞切片、完整 spot 切片及邻近 spot 切片，经病理基础模型（PFM）处理后回归基因表达；推理时仅需细胞切片与上下文切片即可预测单个细胞的转录谱。通过 conda 环境与 pip 安装，提供预处理、训练、推理三个教程笔记本。使用需自行准备病理基础模型权重（UNI、Hoptimus0、Phikon v2）与 HEST-1k 数据集路径配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 spot 级监督实现 H&E 图像到细胞级基因表达的预测
- 支持更换不同病理基础模型（UNI/Hoptimus0/Phikon v2）作为特征提取前端
- 提供预处理、训练、推理三部分教程笔记本
- 引用文献列表经 GitHub Actions 每周自动更新

## 适用场景

- 从已有 H&E 切片图像生成单细胞分辨率的空间基因表达预测
- 在无单细胞测序数据的组织样本上做虚拟空间转录组推断
- 病理组学研究中将组织形态与分子程序关联分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L13: **DeepSpot2Cell predicts virtual single-cell spatial transcriptomics as follows:** (1) During training, the model t
> L26: conda env create -f environment.yaml
> L28: pip install -e .

## 星数曲线

```mermaid
xychart-beta
    title "ratschlab/DeepSpot2Cell 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-24 23 → 2026-12-23 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d948c826654b` · [字段定义](../../DATASET.md)*
