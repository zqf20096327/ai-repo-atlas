# Project-MONAI/MONAILabel

⭐ 926 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Project-MONAI/MONAILabel) · [官网](https://monai.readthedocs.io/projects/label/en/latest/) · 组织维护

**医学影像 AI 辅助标注与模型训练的服务-客户端工具**

服务器-客户端架构的医学影像标注系统：通过 DeepGrow、DeepEdit、SAM2 等模型提供交互式与自动分割/分类，并在用户交互中持续学习（主动学习）。开发者可按 serverless 方式构建标注应用并经 MONAI Label Server 暴露为服务；终端用户（临床医生、技师、标注员）通过 3D Slicer、OHIF、QuPath、CVAT 等查看器插件进行标注。支持放射、病理、内镜视频三类场景，经 DICOMWeb 连接 PACS。README 明确警告不可暴露于公网，仅可在可信局域网部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交互式标注模型：DeepGrow、DeepEdit、SAM2（2D/3D）
- 支持 3D Slicer、OHIF、MITK、QuPath、Digital Slide Archive、CVAT 查看器集成
- DICOMWeb 连接 PACS，支持本地数据存储
- Model-Zoo 集成全身/全脑分割、肺结节检测、肿瘤分割等模型

## 适用场景

- 放射科 CT/MRI 影像的器官与肿瘤交互式分割标注
- 病理 WSI 图像的细胞核分割与分类标注
- 内镜视频的分割、器械追踪与主动学习训练
- 基于 Model-Zoo bundle 的自定义解剖结构标注应用

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L12: MONAI Label is a server-client system that facilitates interactive medical image annotation by using AI. It is an
> L65: - Framework for developing and deploying MONAI Label Apps to train and infer AI models
> L152: MONAI Label supports the following OS with **GPU/CUDA** enabled. For more details instruction, please see the inst

## 星数曲线

```mermaid
xychart-beta
    title "Project-MONAI/MONAILabel 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 911 --> 927
    line [913, 912, 913, 915, 916, 918, 920, 919, 921, 922, 923, 922, 923, 924, 926, 926]
```

2026-11-20 913 → 2026-12-19 926（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `887b222f8b53` · [字段定义](../../DATASET.md)*
