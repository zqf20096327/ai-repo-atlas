# qualcomm/ai-hub-models

⭐ 1,289 · Python · BSD-3-Clause · 推送 2026-12-18 · [GitHub](https://github.com/qualcomm/ai-hub-models) · [官网](https://aihub.qualcomm.com/models) · 组织维护

**面向高通设备部署的优化机器学习模型库**

高通官方维护的模型集合，收录生成式 AI 与计算机视觉两类模型（图像生成、文本生成、图像分类、图像编辑、超分辨率等），每个模型针对高通设备的延迟与内存做了部署优化。提供 PyPI 包与 qai-hub-models CLI，支持浏览目录、下载可部署资产（tflite/ONNX/QNN 等运行时格式）、从源码导出量化模型，并通过 Qualcomm AI Hub Workbench 在云端托管的高通真机上编译、剖析与评估。导出评估需配置 Qualcomm ID 与 API token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 支持目录浏览、模型详情/评估/性能查询与可部署资产下载
- 支持 Qualcomm AI Engine Direct、LiteRT (TensorFlow Lite)、ONNX 三种端侧运行时
- 覆盖 CPU/GPU/NPU 计算单元与 FP32/FP16/INT8 等精度组合
- 各模型附带 Python 端到端 demo（含前后处理），可本地 PyTorch 推理或云端高通设备加速推理

## 适用场景

- 为骁龙手机/IoT/汽车/X Elite 平台挑选并下载可部署的模型格式
- 在云端托管高通真机上量化、编译并评估自有模型
- 用 Python demo 跑通模型端到端推理流程

## 场景标签

`图像生成` `图像视频处理` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L8: The Qualcomm® AI Hub Models are a collection of
> L9: state-of-the-art machine learning models optimized for deployment on Qualcomm® devices.
> L49: qai-hub-models fetch mobilenet_v2 --runtime tflite --precision float # download a deployable asset

## 星数曲线

```mermaid
xychart-beta
    title "qualcomm/ai-hub-models 星数(近 18 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1263 --> 1291
    line [1265, 1267, 1269, 1270, 1272, 1270, 1273, 1277, 1278, 1280, 1282, 1283, 1284, 1285, 1286, 1288, 1289, 1289]
```

2026-11-20 1,265 → 2026-12-19 1,289（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `0f196c7f3a5c` · [字段定义](../../DATASET.md)*
