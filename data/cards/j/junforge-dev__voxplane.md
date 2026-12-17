# junforge-dev/voxplane

⭐ 292 · Python · 推送 2026-12-17 · [GitHub](https://github.com/junforge-dev/voxplane) · [官网](https://junforge-dev.github.io/voxplane/) · 组织维护 · 中文 README

**面向影像科与研究者的跨平台 DICOM 阅片与分割工作台**

基于 Qt 6/QML 与 OpenGL 的桌面 DICOM 工作台，支持 CT/MR/PET 阅片、MPR/CPR/3D/4D 重建、PET/CT 融合、测量标注、阈值分割与 PACS（DICOMweb/DIMSE）查询导入。可选本地 AI：TotalSegmentator CT 多器官与肾囊肿分割、MONAI 肺结节候选检测、PyRadiomics 14 项组学，安装后离线推理，影像保留本机。提供 Windows 安装版/便携版与 macOS Apple Silicon 包，结果可导出 PDF/CSV/DICOM SEG/SR/NRRD。AI 结果需人工确认精修，暂不支持 NIfTI 与动态 PET。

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

- 本地 AI 分割：TotalSegmentator 多器官/肾囊肿与 MONAI 肺结节检测，离线推理
- MPR/CPR/3D/4D 重建、PET/CT 融合与 2–4 序列对比
- DICOMweb 与传统 DIMSE（C-ECHO/C-FIND/C-MOVE）PACS 查询导入
- 导出 DICOM SEG/SR、NRRD、PDF/CSV 报告与 CT 批量统计

## 适用场景

- 在本地打开 CT/MR/PET 影像做逐层阅片与多平面重建
- 从 PACS 查询下载序列并整理测量结果
- 对 CT 做器官自动分割、肺结节候选检测并批量导出组学 CSV
- 把分割与测量结果导出为 DICOM SEG/SR 或科研 CSV

## 场景标签

`科研工具` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L9: VoxPlane 是开源的桌面 DICOM 工作台。打开 CT、MR 和 PET 影像，可以逐层阅片、做多平面重建和融合，也可以测量、修改分割轮廓、把选中的结果导出为 PDF 或科研 CSV。普通阅片无需配置 AI。
> L50: |本地 AI|TotalSegmentator CT 多器官与肾囊肿分割（3 mm 快速模型）、MONAI 肺结节候选检测与 PyRadiomics 14 项 CT 病灶组学；组学独立开关、慢网断点续传与清华镜像重试、底部全局状态
> L90: - **离线推理与全局取消**：连接已有或应用隔离的 TotalSegmentator 环境，在本地离线计算当前时相的完整 CT，影像数据始终保留在本机；托管环境支持 CPU / Apple MPS（Windows x64、mac

## 星数曲线

```mermaid
xychart-beta
    title "junforge-dev/voxplane 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-16", "2026-12-17"]
    y-axis "stars" 291 --> 311
    line [307, 308, 307, 308, 309, 310, 292, 292]
```

2026-11-18 307 → 2026-12-17 292（-15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `c1dc9c029d3b` · [字段定义](../../DATASET.md)*
