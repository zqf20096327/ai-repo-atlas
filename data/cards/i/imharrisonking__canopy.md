# imharrisonking/canopy

⭐ 14 · Jupyter Notebook · MIT · 推送 2026-12-09 · [GitHub](https://github.com/imharrisonking/canopy) · 个人维护

**卫星影像建筑物轮廓分割项目，附光伏筛查路线图**

以建筑物轮廓分割为核心的地球观测研究项目：第一阶段在伦敦 Limehouse 82 张人工标注影像块上微调 ResNet34 骨干的 U-Net（PyTorch + fastai，渐进式缩放与加权 focal loss）；下一阶段使用 SpaceNet 2 数据集，随后开展基于面积的光伏筛查试点。提供 CLI（canopy prepare-spacenet2）完成影像-标签配对、重投影、掩膜栅格化、空间分块划分与 SHA-256 清单输出，用 uv 管理环境，历史实验以 legacy 笔记本形式保留供参考。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- U-Net（ResNet34 骨干）屋顶分割实验及 82 张人工标注影像块
- prepare-spacenet2 CLI：标签重投影、掩膜栅格化、空间分块划分与快照清单
- 内置约 9.8 MB 巴黎真实影像/标签冒烟测试夹具，离线运行测试
- 输出 split-map 与 label-gallery 预览及 SHA-256 校验清单

## 适用场景

- 从卫星影像制备建筑物分割训练快照
- 复现或扩展屋顶分割实验
- 开展基于屋顶面积的太阳能光伏筛查研究

## 场景标签

`目标检测` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: Canopy is a building footprint segmentation project with a roadmap for area-based solar PV screening. The next phase
> L5: The original rooftop experiment fine-tuned a ResNet34-backed U-Net on an AWS EC2 GPU using PyTorch and fastai, with 

## 星数曲线

```mermaid
xychart-beta
    title "imharrisonking/canopy 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-10 14 → 2026-12-11 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `c27fb8b0044b` · [字段定义](../../DATASET.md)*
