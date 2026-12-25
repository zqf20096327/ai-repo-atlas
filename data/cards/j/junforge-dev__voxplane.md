# junforge-dev/voxplane

⭐ 277 · Python · 推送 2026-12-23 · [GitHub](https://github.com/junforge-dev/voxplane) · [官网](https://junforge-dev.github.io/voxplane/) · 组织维护 · 中文 README

**本地运行的 macOS/Windows DICOM 阅片器，浏览 CT/MR/PET 与分割**

面向医学影像阅片的桌面应用：从文件夹或 ZIP/RAR/7z 等压缩包打开大型 CT 序列，提供 2D 阅片、MPR/CPR 重建、3D 体绘制、PET/CT 融合与 SUV 测量、ROI/VOI 统计与阈值/画笔三维分割。通过 DICOMweb（QIDO/WADO）与 DIMSE（C-ECHO/C-FIND/C-MOVE）连接 PACS。可选安装 TotalSegmentator、MONAI、PyRadiomics 做器官分割、肺结节候选与影像组学。macOS 包未经公证，Windows 包未签名。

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

- 1,000 层 CT 文件夹打开 0.565 秒出首图，安装包小于 85 MB
- DICOMweb 与 DIMSE 双通道连接 PACS
- 可选本地 AI：TotalSegmentator 器官分割、MONAI 肺结节候选
- 导出 DICOM SEG、TID 1500 SR、PDF 报告与匿名 DICOM

## 适用场景

- 本机浏览大型 CT/MR/PET 序列并做 MPR 与 3D 重建
- 从 PACS 查询下载影像后完成测量与标注
- 与 3D Slicer 交换 DICOM SEG/NRRD 分割结果
- 批量计算 VOI 体积、HU 统计并导出科研 CSV

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L60: - 可选本地 AI　TotalSegmentator 进行 CT 器官分割、生成肾囊肿候选掩膜。MONAI 提供肺结节候选框与评分，供人工复核。
> L61: - 影像组学　PyRadiomics 从 CT 与对齐的三维掩膜提取特征，可独立安装。肺结节候选框需先勾画或导入掩膜。

## 星数曲线

```mermaid
xychart-beta
    title "junforge-dev/voxplane 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 274 --> 313
    line [308, 307, 308, 309, 310, 292, 277, 278, 277]
```

2026-11-26 308 → 2026-12-25 277（-31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6ada2a38f291` · [字段定义](../../DATASET.md)*
