# roboflow/inference

⭐ 2,528 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/roboflow/inference) · [官网](https://inference.roboflow.com) · 组织维护

**自托管计算机视觉推理服务器：让任意设备运行视觉模型与工作流**

Roboflow 开源的推理服务器，将本地或边缘设备变为可运行视觉模型的服务端：自托管微调模型，调用 Florence-2、CLIP、SAM2 等基础模型，通过 Workflows 组合检测、分类、分割、跟踪、OCR、条码识别等模块，并可管理摄像头视频流、发送事件通知、对接外部系统。通过 REST API 或 Python SDK 调用，Docker 部署，支持 NVIDIA Jetson 与树莓派等设备。无 API key 可用预训练模型；私有模型/工作流、企业功能（模型监控、设备管理）需 Roboflow 账户或企业合同。核心为 Apache 2.0，企业目录 source-available。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Workflows 可组合模型链：检测/跟踪/计数/测量并对接外部系统
- 支持 RTSP 流、摄像头硬件加速、多进程与 GPU batching
- 无 API key 即可访问预训练与基础模型及公共 Workflows
- 提供 REST API（OpenAPI/Redoc 文档）与 inference-sdk

## 适用场景

- 在边缘设备上自托管部署视觉检测模型
- 对实时视频流做目标跟踪、区域计时与事件通知
- 搭建车牌识别、人脸模糊、智能停车等视觉服务
- 本地开发后切换到云端设备进行生产部署

## 场景标签

`推理引擎` `目标检测` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L17: Inference turns any computer or edge device into a command center for your computer vision projects.
> L57: A key component of Inference is Workflows, composable blocks of common functionality that give models a common inte
> L113: You can use its API to run models and workflows on images and video streams.

## 星数曲线

```mermaid
xychart-beta
    title "roboflow/inference 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-31"]
    y-axis "stars" 2499 --> 2530
    line [2501, 2502, 2503, 2506, 2509, 2510, 2511, 2510, 2513, 2517, 2518, 2519, 2523, 2524, 2523, 2524, 2526, 2527, 2528, 2528]
```

2026-12-01 2,501 → 2026-12-31 2,528（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `241eb1058129` · [字段定义](../../DATASET.md)*
