# volume-em/empanada-napari

⭐ 42 · Python · BSD-3-Clause · 推送 2026-11-06 · [GitHub](https://github.com/volume-em/empanada-napari) · [官网](https://empanada.readthedocs.io/en/latest/empanada-napari.html) · 组织维护

**napari 插件：电镜图像 2D/3D 全景分割**

empanada-napari 是一个 napari 插件，用于对细胞 2D/3D 电子显微镜图像运行深度学习全景分割模型。内置 MitoNet（线粒体）、NucleoNet（细胞核）、DropNet（脂滴）等预训练模型，提供 2D/3D 推理、分块与合并、标签处理（形态学操作、计数、过滤、拆分）、微调训练补丁制作及分割结果导出等功能。需要 Python ≥3.12 与 napari ≥0.9，通过 pip 或 conda 安装，在 napari Plugins 菜单中加载使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MitoNet/NucleoNet/DropNet 预训练分割模型
- 2D/3D 推理支持 ROI、填孔、腐蚀/膨胀等后处理
- 分块/合并工具处理大体积图像
- 支持制作训练补丁并导出/导入模型

## 适用场景

- 对电镜图像中的线粒体做实例分割
- 对大体积 3D 电镜数据分块推理后合并结果
- 制作成对灰度-掩码训练补丁用于微调模型

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L29: empanada is a tool for deep learning-based panoptic segmentation of 2D and 3D electron microscopy images of cells.
> L30: This plugin allows the running of panoptic segmentation models trained in empanada within napari.
> L58: python -m pip install empanada-napari

## 星数曲线

```mermaid
xychart-beta
    title "volume-em/empanada-napari 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-10", "2026-12-12", "2026-12-23", "2026-12-24"]
    y-axis "stars" 37 --> 43
    line [38, 39, 40, 41, 42, 42]
```

2026-11-25 38 → 2026-12-24 42（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `06f742e867de` · [字段定义](../../DATASET.md)*
