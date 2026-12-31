# junforge-dev/voxplane

⭐ 277 · Python · 推送 2026-12-30 · [GitHub](https://github.com/junforge-dev/voxplane) · [官网](https://junforge-dev.github.io/voxplane/) · 个人维护 · 中文 README

**本地运行的 macOS/Windows DICOM 阅片器，支持大体积 CT 序列与 AI 分割**

面向影像阅片的桌面应用：从文件夹或 ZIP/RAR 等压缩包打开大型 CT 序列，支持 MPR/CPR 重建、3D 体绘制、PET/CT 融合与 SUV 测量、测量标注与三维分割。通过 DICOMweb（QIDO-RS/WADO-RS）与 DIMSE（C-ECHO/C-FIND/C-MOVE/C-STORE）对接 PACS。可选安装 TotalSegmentator、MONAI、PyRadiomics 做本地器官分割、肺结节候选与影像组学特征提取。提供 macOS 与 Windows 安装包，也可用 uv 从源码运行；Mac 包未经 Apple 公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拖入即阅：3,600 层 CT 序列与 1 GB ZIP 直接打开（附基准表）
- PACS 对接：DICOMweb 与 DIMSE（C-ECHO/C-FIND/C-MOVE/C-STORE）
- 可选本地 AI：TotalSegmentator 器官分割、MONAI 肺结节候选
- 导出 DICOM SEG、TID 1500 SR、匿名 DICOM 与 3D Slicer 格式交换

## 适用场景

- 在 Mac 或 Windows 上本地查看大型 CT/MR/PET 序列并做 MPR 与 3D 重建
- 从科室 PACS 查询下载影像后离线阅片与测量
- 用本地 AI 分割生成器官掩膜后人工复核并批量统计体积与 HU
- 导出 DICOM SEG/SR 或匿名 DICOM 用于科研交付

## 场景标签

 · 领域:医疗影像/桌面工具

## 证据(README 行号)

> L1: # VoxPlane · DICOM 阅片器
> L69: - 可选本地 AI　TotalSegmentator 进行 CT 器官分割、生成肾囊肿候选掩膜。MONAI 提供肺结节候选框与评分，供人工复核。
> L70: - 影像组学　PyRadiomics 从 CT 与对齐的三维掩膜提取特征，可独立安装。肺结节候选框需先勾画或导入掩膜。

## 星数曲线

```mermaid
xychart-beta
    title "junforge-dev/voxplane 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-06", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-31"]
    y-axis "stars" 274 --> 313
    line [308, 309, 310, 292, 277, 278, 277, 277]
```

2026-12-02 308 → 2026-12-31 277（-31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2d54ae937e3b` · [字段定义](../../DATASET.md)*
