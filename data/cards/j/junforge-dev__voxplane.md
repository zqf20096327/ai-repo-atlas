# junforge-dev/voxplane

⭐ 310 · Python · 推送 2026-12-13 · [GitHub](https://github.com/junforge-dev/voxplane) · [官网](https://junforge-dev.github.io/voxplane/) · 组织维护 · 中文 README

**面向影像科与研究的跨平台 DICOM 阅片工作台，含本地 AI 分割**

基于 Qt 6 / QML 与 OpenGL 的本地桌面 DICOM 工作台，覆盖 CT、MR 与 PET 阅片：支持 PACS（DICOMweb 与 DIMSE）查询导入、MPR/CPR 重建、体绘制 3D、PET/CT 融合、测量标注、阈值分割、CT 水模 QA 与 SEG/SR/NRRD 导出。AI 部分为可选模块：TotalSegmentator 多器官与肾囊肿分割、MONAI 肺结节候选检测、PyRadiomics 14 项病灶组学，均在本机离线推理，需单独一键安装且默认关闭，结果需人工核查精修。提供 macOS（Apple Silicon）与 Windows 安装包，亦可 uv 运行。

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

- 本地 AI：TotalSegmentator 器官/肾囊肿分割、MONAI 肺结节检测、PyRadiomics 14 项组学
- 安装后离线推理，影像保留本机，权重带 SHA-256 校验与断点续传
- PACS 接入：DICOMweb（QIDO-RS/WADO-RS）与传统 DIMSE（C-ECHO/C-FIND/C-MOVE）
- MPR/CPR、体绘制 3D、CT 多时相 4D、PET/CT 融合与手动刚性配准

## 适用场景

- 在本地工作站完成 CT/MR/PET 阅片、重建与测量
- 通过 PACS 查询并导入检查序列进行阅片
- 对 CT 做器官与肾囊肿自动分割并精修导出 SEG/NRRD
- 提取肺结节与病灶的 14 项影像组学指标

## 场景标签

`目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L9: 面向 CT、MR 与 PET 的跨平台 DICOM 工作台，集阅片、三维重建、影像融合与测量分割于一体。支持 **本地 AI 多器官与肾囊肿分割（TotalSegmentator）、肺结节检测（MONAI）与 14 项病灶影像组学（
> L48: |本地 AI|TotalSegmentator CT 多器官与肾囊肿分割（3 mm 快速模型）、MONAI 肺结节候选检测与 PyRadiomics 14 项 CT 病灶组学；组学独立开关、慢网断点续传与清华镜像重试、底部全局状态
> L81: 在 **设置 → AI** 打开 **启用本地 AI**，在 **CT 器官与病灶分割** 旁点击 **一键安装**。器官分割和肾囊肿分析共用同一份 TotalSegmentator（3 mm 快速模型）；兼容已有环境或缺失模型自

## 星数曲线

```mermaid
xychart-beta
    title "junforge-dev/voxplane 星数(近 8 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-20", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-14"]
    y-axis "stars" 305 --> 311
    line [306, 307, 308, 307, 308, 309, 310, 310]
```

2026-11-15 306 → 2026-12-14 310（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `3977744bbfaa` · [字段定义](../../DATASET.md)*
