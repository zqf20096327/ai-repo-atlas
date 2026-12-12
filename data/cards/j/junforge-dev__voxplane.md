# junforge-dev/voxplane

⭐ 310 · Python · 推送 2026-12-08 · [GitHub](https://github.com/junforge-dev/voxplane) · [官网](https://junforge-dev.github.io/voxplane/) · 组织维护 · 中文 README

**跨平台 CT/MR/PET DICOM 工作台，含本地 AI 分割与结节检测**

面向 CT、MR 与 PET 的桌面 DICOM 工作台，功能涵盖二维阅片与序列对比、MPR/CPR 重建、体绘制 3D、CT 4D、PET/CT 融合、测量标注与分割、DICOMweb 与 DIMSE（C-ECHO/C-FIND/C-MOVE）的 PACS 查询导入、QA/MTF 分析及 SEG/SR/NRRD/CSV/PDF 导出。AI 部分全部本地离线推理：TotalSegmentator 多器官与肾囊肿分割、MONAI 肺结节候选检测、PyRadiomics 14 项病灶组学，支持一键安装隔离环境、清华镜像重试与断点续传。提供 macOS（含 Apple Silicon）与 Windows 安装版/便携版，源码可用 uv 运行。自动分割结果声明仅供研究辅助核查，需人工确认精修。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地离线 AI：TotalSegmentator 器官/肾囊肿分割、MONAI 肺结节检测、PyRadiomics 14 项组学
- DICOMweb（QIDO-RS/WADO-RS）与传统 DIMSE（C-ECHO/C-FIND/C-MOVE）PACS 接入
- MPR/CPR/3D 体绘制、PET/CT 融合与 CT 4D 多时相
- 工作区保存/恢复、SEG/SR/NRRD 导出与三语界面

## 适用场景

- 本地阅片并做 MPR、3D 与 PET/CT 融合分析
- 从 PACS 查询下载检查并导入阅片
- 对 CT 做器官自动分割并精修后导出 SEG/NRRD
- 提取肺结节候选与病灶影像组学指标

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L9: 面向 CT、MR 与 PET 的跨平台 DICOM 工作台，集阅片、三维重建、影像融合与测量分割于一体。支持 **本地 AI 多器官与肾囊肿分割（TotalSegmentator）、肺结节检测（MONAI）与 14 项病灶影像组学（
> L40: |本地 AI|TotalSegmentator CT 多器官与肾囊肿分割（3 mm 快速模型）、MONAI 肺结节候选检测与 PyRadiomics 14 项 CT 病灶组学；组学独立开关、慢网断点续传与清华镜像重试、底部全局状态
> L66: - **离线推理与全局取消**：连接已有或应用隔离的 TotalSegmentator 环境，在本地离线计算当前时相的完整 CT，影像数据始终保留在本机；托管环境支持 CPU / Apple MPS（Windows x64、mac

## 星数曲线

```mermaid
xychart-beta
    title "junforge-dev/voxplane 星数(近 8 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-11-20", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-12"]
    y-axis "stars" 305 --> 311
    line [306, 307, 308, 307, 308, 309, 310, 310]
```

2026-11-13 306 → 2026-12-12 310（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `bca7d3bf1b04` · [字段定义](../../DATASET.md)*
