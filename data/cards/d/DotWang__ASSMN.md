# DotWang/ASSMN

⭐ 46 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/DotWang/ASSMN) · 个人维护

**高光谱图像分类的论文官方代码仓库**

TGRS 2020 论文《Adaptive Spectral–Spatial Multiscale Contextual Feature Extraction for Hyperspectral Image Classification》的官方 PyTorch 实现，提供 trainval.py 训练/评估脚本与 infer.py 推理脚本，支持 Indian Pines 等高光谱数据集，评估结果写入 .mat 文件并生成分类图。运行环境为 PyTorch 1.1 与 Python 3.5，训练与推理通过 CUDA_VISIBLE_DEVICES 指定 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ASSMN 模型的官方 PyTorch 实现
- 提供训练评估（trainval.py）与推理（infer.py）脚本
- 支持 PCA 降维等可配置参数
- 附 BibTeX 引用条目

## 适用场景

- 复现论文中的高光谱图像分类实验
- 在自己采集的高光谱数据上训练分类模型
- 用已保存模型生成分类图

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L1: # Adaptive Spectral–Spatial Multiscale Contextual Feature Extraction for Hyperspectral Image Classification (TGRS 20
> L11: 1. Install Pytorch 1.1 with Python 3.5.
> L24: CUDA_VISIBLE_DEVICES=0 python trainval.py \

## 星数曲线

```mermaid
xychart-beta
    title "DotWang/ASSMN 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-12-23 46 → 2026-12-26 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e4223c4d607e` · [字段定义](../../DATASET.md)*
