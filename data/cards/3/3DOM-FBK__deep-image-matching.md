# 3DOM-FBK/deep-image-matching

⭐ 563 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/3DOM-FBK/deep-image-matching) · [官网](https://3dom-fbk.github.io/deep-image-matching/) · 组织维护

**面向摄影测量的深度学习多视图图像匹配工具箱**

为 SfM 软件提供多视图图像匹配的开源工具：集成深度学习与手工局部特征提取器（SuperPoint、DISK、ALIKED、RIPE、SIFT 等）与匹配器（LightGlue、RoMa、LoFTR 变体等），将关键点与匹配结果导出至 COLMAP 数据库、Agisoft Metashape（Bundler 格式）、OpenMVG 和 MicMac，支持大图分块、旋转图像与图聚类。提供 CLI、Python 库与 GUI 三种使用方式，含示例数据集与 Colab 演示。需 Python 3.11–3.13，推荐 uv 安装；部分流水线需 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 10 种特征提取器与 6 种匹配器（含 RoMa 稠密匹配）
- 导出结果至 COLMAP / Metashape / OpenMVG / MicMac
- 支持大格式图像分块与旋转不变流水线
- 提供 CLI、Python 库与 Colab notebook 使用方式

## 适用场景

- 为历史照片或高分辨率影像做摄影测量三维重建
- 为 COLMAP/Metashape 工作流补充深度学习匹配特征
- 处理带旋转的多视角图像匹配

## 场景标签

 · 领域:计算机视觉/摄影测量

## 证据(README 行号)

> L11: Multiview matcher for SfM software. It supports deep-learning and hand-crafted local features and matchers, and exp
> L19: - Multiview matching, with graph-based clustering
> L24: - Compatibility with several SfM software; SfM can also be run directly in DIM with pycolmap

## 星数曲线

```mermaid
xychart-beta
    title "3DOM-FBK/deep-image-matching 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-05", "2026-12-14", "2026-12-17", "2026-12-22", "2026-12-23"]
    y-axis "stars" 557 --> 564
    line [558, 559, 560, 561, 562, 563, 563]
```

2026-11-24 558 → 2026-12-23 563（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ffa295ace139` · [字段定义](../../DATASET.md)*
