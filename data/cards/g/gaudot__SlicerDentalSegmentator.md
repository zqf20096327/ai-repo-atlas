# gaudot/SlicerDentalSegmentator

⭐ 213 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/gaudot/SlicerDentalSegmentator) · 个人维护

**给牙科/颌面影像工作者自动分割 CT/CBCT 的 3D Slicer 扩展**

基于 nnU-Net 框架的 3D Slicer 扩展，对头面部与牙科 CT/CBCT 体数据做全自动五类解剖结构分割（上颌骨与颅骨、下颌骨、上下牙列、下颌管），无需手动初始化。训练集 470 例、独立评估 256 例（来自 7 家机构）。首次启动自动安装模型权重、PyTorch、PyTorch Lightning 与 nnU-Net v2；分割结果可在 Segment Editor 中继续编辑并导出。README 还收录多项独立验证与应用文献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次运行生成 5 类解剖结构的多类别分割
- 基于 nnU-Net v2，首次启动自动安装权重与依赖
- CUDA 可用时 GPU 加速推理，CPU 回退前弹确认框
- 结果可在 3D Slicer 内细化、可视化并多格式导出

## 适用场景

- 临床/科研中从牙科 CBCT 快速获得牙列与下颌管分割
- 正畸与种植研究中的牙齿与颌骨三维模型导出
- 颅颌面外科手术规划前的自动分割预处理
- 作为基线工具参与牙科影像分割方法比较研究

## 场景标签

`科研工具` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L3: **Fully automatic AI-powered segmentation of Head and Dental CT and CBCT images in 3D Slicer.**
> L5: DentalSegmentator is an open-source deep learning extension for **automatic multiclass segmentation of dento-maxillo
> L13: DentalSegmentator automatically generates five anatomical segmentations from a single CT or CBCT volume:

## 星数曲线

```mermaid
xychart-beta
    title "gaudot/SlicerDentalSegmentator 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-18", "2026-12-19"]
    y-axis "stars" 200 --> 214
    line [201, 202, 203, 204, 205, 204, 206, 207, 208, 209, 210, 211, 212, 213, 213]
```

2026-11-20 201 → 2026-12-19 213（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `25c954434aa0` · [字段定义](../../DATASET.md)*
