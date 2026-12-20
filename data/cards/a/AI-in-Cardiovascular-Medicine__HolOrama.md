# AI-in-Cardiovascular-Medicine/HolOrama

⭐ 25 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/AI-in-Cardiovascular-Medicine/HolOrama) · [官网](https://holorama.readthedocs.io/en/latest/) · 组织维护

**心血管影像分析 GUI：分割、标注与融合 IVUS/OCT/CCTA**

面向心血管介入与影像研究的桌面图形界面应用，读取 DICOM/NIfTi 格式的血管内超声（IVUS）、光学相干断层（OCT）与冠脉 CT 血管成像（CCTA）数据。功能覆盖：IVUS/OCT 逐帧查看、手动与自动轮廓勾画、自动门控与呼吸运动校正、指标报告生成；CCTA 的 2D 刷子标注与 3D 体渲染；以及将血管内拉回数据与 CCTA 几何对齐、缩放并融合为单一网格，可导出供 CFD 使用的网格。自动分割通过内置 nnU-Net ONNX 模型由 onnxruntime 运行，Windows 走 DirectML、Linux 可选 CUDA，无 GPU 时回退 CPU。提供 Windows 安装包，也可用 uv 从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 nnU-Net IVUS 管腔自动分割模型（5 MB ONNX，onnxruntime 运行，无 PyTorch）
- IVUS/OCT 手动轮廓勾画、自动门控与呼吸运动校正
- CCTA 多标签 2D 标注与 3D 体渲染，可提取冠脉/主动脉 NIfTi 掩膜或 STL 网格
- IVUS/OCT 拉回与 CCTA 几何自动对齐、缩放并融合，支持导出 CFD 就绪网格

## 适用场景

- 对 IVUS/OCT 序列逐帧分割、量化并生成逐帧指标报告
- 对 CCTA 体数据做冠脉分割标注并 3D 可视化
- 将血管内影像与 CCTA 融合为统一几何用于血流动力学仿真
- 导出分割数据（NIfTi/csv）用于机器学习模型训练

## 场景标签

 · 领域:医学影像/心血管科研

## 证据(README 行号)

> L8: # HolOrama: A unified platform for cardiac image analysis
> L72: - **Automatic segmentation**: the nnU-Net IVUS lumen model is bundled as a 5 MB ONNX file and runs with onnxruntime
> L79: This application is designed for IVUS, OCT and CCTA images in DICOM or NIfTi format and offers the following functi

## 星数曲线

```mermaid
xychart-beta
    title "AI-in-Cardiovascular-Medicine/HolOrama 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 20 --> 26
    line [21, 22, 23, 24, 25, 25]
```

2026-11-21 21 → 2026-12-20 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2dba73104253` · [字段定义](../../DATASET.md)*
