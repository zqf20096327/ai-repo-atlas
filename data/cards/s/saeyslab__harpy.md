# saeyslab/harpy

⭐ 90 · Python · BSD-3-Clause · 推送 2026-11-29 · [GitHub](https://github.com/saeyslab/harpy) · [官网](https://harpy.readthedocs.io/en/latest/) · 组织维护

**面向科研的单细胞空间组学分析 Python 库**

scverse 生态中的空间转录组学与空间蛋白质组学分析库，桥接 SpatialData 与 AnnData、Scanpy、Squidpy 等下游工具。提供 out-of-core 图像预处理、分块分割、按细胞特征聚合（生成 AnnData 表）、深度特征提取、像素级与细胞级聚类等功能；基于 Dask 的分块工作流可扩展到大规模图像，GPU 加速为可选项。由 Saeys Lab 与 VIB 团队维护，通过 PyPI 安装，BSD 3-Clause 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 SpatialData 的可互操作输出（Zarr backed 存储，按组件写入）
- Dask 分块工作流处理大规模图像，可选 CuPy/PyTorch GPU 加速
- 覆盖分割、特征提取、聚类与空间分析的计算构件
- 提供 spatiato（napari 接口）与 harpy-vitessce 可视化生态组件

## 适用场景

- 对空间转录组学数据做预处理、分割与细胞级特征聚合
- 构建高度多重成像的单细胞表示并做聚类分析
- 在 napari 中交互式探索 SpatialData 存储
- 用 Vitessce 交互式可视化分析结果

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L31: Harpy is a spatial omics analysis library for spatial transcriptomics and proteomics, and part of the scverse ecosy
> L33: In practice, Harpy offers fast, out-of-core image preprocessing, tiled segmentation, along with efficient aggregati
> L38: - **Scales to (very) large images**: tiled workflows with Dask; optional GPU acceleration with CuPy and PyTorch.

## 星数曲线

```mermaid
xychart-beta
    title "saeyslab/harpy 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-11-08", "2026-11-16", "2026-11-25", "2026-11-30"]
    y-axis "stars" 78 --> 91
    line [79, 88, 89, 90, 90]
```

2026-10-28 79 → 2026-11-30 90（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `f4cc4a33ec32` · [字段定义](../../DATASET.md)*
