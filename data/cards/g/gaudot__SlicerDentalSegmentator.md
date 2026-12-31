# gaudot/SlicerDentalSegmentator

⭐ 217 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/gaudot/SlicerDentalSegmentator) · 个人维护

**3D Slicer 插件：全自动分割牙颌 CT/CBCT 影像**

基于 nnU-Net 框架的 3D Slicer 扩展，对颌面部 CT 与 CBCT 扫描自动生成五类解剖结构分割（上颌骨与上颅、下颌骨、上下牙列、下颌管），无需手动初始化。训练数据 470 例、独立评估 256 例、来自 7 家机构。经 3D Slicer Extension Manager 安装，首次运行自动安装模型权重与 PyTorch、PyTorch Lightning、nnU-Net v2 依赖；支持 CUDA 加速推理，无 CUDA 时可用 CPU 但耗时更长。结果可在 Segment Editor 细化并导出三维模型。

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

- 单卷输入自动生成五类解剖结构分割
- 基于 nnU-Net v2，训练数据覆盖 7 家机构 470 例 CT/CBCT
- 经 3D Slicer Extension Manager 安装，首次启动自动装依赖
- 支持 CUDA GPU 加速，结果可导出与表面平滑

## 适用场景

- 牙科科研中批量自动分割 CT/CBCT 影像
- 牙移植、正畸等临床研究的数字化工作流
- 导出三维模型用于有限元分析或手术规划

## 场景标签

`科研工具` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L3: **Fully automatic AI-powered segmentation of Head and Dental CT and CBCT images in 3D Slicer.**
> L5: DentalSegmentator is an open-source deep learning extension for **automatic multiclass segmentation of dento-maxillo
> L110: **GPU acceleration:** CUDA-compatible devices can accelerate inference. If CUDA is unavailable, processing may tak

## 星数曲线

```mermaid
xychart-beta
    title "gaudot/SlicerDentalSegmentator 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 205 --> 218
    line [206, 207, 208, 209, 210, 211, 212, 213, 214, 215, 217, 217]
```

2026-12-02 206 → 2026-12-31 217（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e8f5f900c84a` · [字段定义](../../DATASET.md)*
