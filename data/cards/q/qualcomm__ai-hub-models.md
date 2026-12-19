# qualcomm/ai-hub-models

⭐ 1,291 · Python · BSD-3-Clause · 推送 2026-12-18 · [GitHub](https://github.com/qualcomm/ai-hub-models) · [官网](https://aihub.qualcomm.com/models) · 组织维护

**面向高通设备部署的优化机器学习模型集合**

Qualcomm AI Hub Models 是针对 Qualcomm 设备优化（延迟、内存等）的机器学习模型集合，覆盖生成式 AI 与计算机视觉等多个类别。提供 pip 安装的 CLI 与 Python API，用于浏览模型目录、下载可部署资产（tflite/ONNX/QNN 等运行时格式）；通过 AI Hub Workbench 在云端托管的高通真机上进行量化、编译、性能剖析与数值评估，并附带端到端 demo（本地 PyTorch CPU/GPU 推理或云端设备加速推理）。使用需注册 Qualcomm ID 并配置 API token。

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

- pip 提供 CLI 与完整包两种安装形式，支持 Python 3.10–3.13
- 支持 QNN、LiteRT (TFLite)、ONNX 三类端侧运行时与 CPU/GPU/NPU 多精度目标
- 云端托管真机上的量化、编译、性能剖析与评估流水线
- 模型目录含图像生成、文本生成、图像分类、超分辨率等类别

## 适用场景

- 为 Snapdragon 手机/PC/IoT 设备导出可部署的模型格式
- 在云端真机上评估模型量化后的精度与性能
- 用 CLI 浏览模型目录并下载部署资产
- 运行端到端 demo 验证模型前后处理流程

## 场景标签

`图像生成` `图像视频处理` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L8: The Qualcomm® AI Hub Models are a collection of
> L9: state-of-the-art machine learning models optimized for deployment on Qualcomm® devices.
> L117: # This runs the model using standard PyTorch kernels via your local CPU or GPU (no NPU support).
> L131: 2. Run **model inference** either locally via PyTorch-CPU, or on a cloud-hosted Qualcomm® device.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c2c32eeccc94` · [字段定义](../../DATASET.md)*
