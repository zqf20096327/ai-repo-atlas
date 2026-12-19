# Project-MONAI/MONAILabel

⭐ 926 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Project-MONAI/MONAILabel) · [官网](https://monai.readthedocs.io/projects/label/en/latest/) · 组织维护

**医学影像智能标注工具：用 AI 辅助医生标注数据集**

服务器-客户端架构的医学影像标注与学习工具：开发者以 serverless 方式构建标注应用并通过 MONAI Label Server 暴露为服务；终端用户（临床医生、标注员）通过 3D Slicer、OHIF、QuPath、CVAT 等查看器交互式标注，模型从用户交互中持续学习。支持放射、病理、内窥镜场景的分割、分类与检测模型，通过 DICOMWeb 连接 PACS，Model-Zoo 提供 SOTA 模型集成。需 GPU/CUDA 环境，仅限可信局域网部署，有已知未修补安全问题。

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

- 服务器-客户端架构，支持单机或多 GPU 本地运行
- 通过 3D Slicer/OHIF/QuPath/CVAT 等查看器交互式标注
- PACS 连接（DICOMWeb）与 Active Learning 工作流
- Model-Zoo 集成 SOTA 模型（SAM2、DeepEdit、DeepGrow 等）

## 适用场景

- 放射科 3D 影像的器官分割标注
- 病理切片细胞核分割与分类标注
- 内窥镜图像/视频的分割与工具追踪标注
- 开发定制医学影像标注应用并部署给临床用户

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L10: MONAI Label is an intelligent open source image labeling and learning tool that enables users to create annotated d
> L12: MONAI Label is a server-client system that facilitates interactive medical image annotation by using AI. It is an
> L80: MONAI Label reduces the time and effort of annotating new datasets and enables the adaptation of AI to the task at 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8abe8b385270` · [字段定义](../../DATASET.md)*
