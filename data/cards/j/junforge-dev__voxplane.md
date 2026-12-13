# junforge-dev/voxplane

⭐ 310 · Python · 推送 2026-12-08 · [GitHub](https://github.com/junforge-dev/voxplane) · [官网](https://junforge-dev.github.io/voxplane/) · 组织维护 · 中文 README

**给放射/影像从业者的跨平台 DICOM 阅片与本地 AI 分割工作站**

基于 Qt 6/QML 与 OpenGL 的原生桌面 DICOM 工作台，覆盖 2D 阅片、MPR/CPR 重建、体绘制 3D、4D 多时相、PET/CT 融合、测量标注与 PACS（DICOMweb/DIMSE）查询导入。AI 部分以可选模块形式提供：TotalSegmentator CT 多器官与肾囊肿分割、MONAI 肺结节候选检测、PyRadiomics 14 项病灶组学，全部本地离线推理，需在设置中单独安装模型环境（共需 10/4/2 GiB 空间），结果需人工复核精修。提供 macOS（Apple Silicon）与 Windows 安装包及便携版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地离线 AI：TotalSegmentator 多器官/肾囊肿分割、MONAI 肺结节检测、PyRadiomics 14 项组学
- 影像数据保留本机，模型权重带 SHA-256 校验与断点续传
- MPR/CPR/3D/4D、PET/CT 融合与 DICOM SEG/SR/NRRD 导入导出
- DICOMweb（QIDO-RS/WADO-RS）与传统 DIMSE（C-ECHO/C-FIND/C-MOVE）PACS 接入

## 适用场景

- 在本地完成 CT/MR/PET 阅片、测量与三维重建
- 从 PACS 查询并导入序列进行阅片分析
- 对 CT 做离线多器官分割和肺结节候选检测后人工精修
- 导出 DICOM SEG/SR 或 NRRD 分割结果用于研究

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L9: 面向 CT、MR 与 PET 的跨平台 DICOM 工作台，集阅片、三维重建、影像融合与测量分割于一体。支持 **本地 AI 多器官与肾囊肿分割（TotalSegmentator）、肺结节检测（MONAI）与 14 项病灶影像组学（
> L44: |本地 AI|TotalSegmentator CT 多器官与肾囊肿分割（3 mm 快速模型）、MONAI 肺结节候选检测与 PyRadiomics 14 项 CT 病灶组学；组学独立开关、慢网断点续传与清华镜像重试、底部全局状态
> L89: 1. **安装与运行条件**：在 CT 的 **CT AI 分析** 侧栏或 **设置 → AI → CT 自动分析** 打开 **启用本地 AI** 并按需安装 **CT 器官与病灶分割**（TotalSegmentator，1

## 星数曲线

```mermaid
xychart-beta
    title "junforge-dev/voxplane 星数(近 8 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-20", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-13"]
    y-axis "stars" 305 --> 311
    line [306, 307, 308, 307, 308, 309, 310, 310]
```

2026-11-14 306 → 2026-12-13 310（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `6b609c858933` · [字段定义](../../DATASET.md)*
