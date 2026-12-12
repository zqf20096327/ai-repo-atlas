# qualcomm/ai-hub-models

⭐ 1,286 · Python · BSD-3-Clause · 推送 2026-12-12 · [GitHub](https://github.com/qualcomm/ai-hub-models) · [官网](https://aihub.qualcomm.com/models) · 组织维护

**面向 Qualcomm 设备部署的优化机器学习模型库**

Qualcomm AI Hub Models 收录一批针对 Qualcomm 设备优化的机器学习模型，按生成式 AI 与计算机视觉等类别组织。提供 qai-hub-models CLI 与 Python API：浏览目录、下载可部署资产（tflite/ONNX/QNN 等运行时格式）、从源码导出并量化模型，并借助 AI Hub Workbench 在云端托管的高通真机上编译、性能分析与评估。包含 Python 端到端示例应用（前置/后处理用 torch 与 numpy 编写），导出与评估需注册 Qualcomm ID 并配置 API token。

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

- 按类别组织的模型目录：生成式 AI（图像/文本生成）与计算机视觉（分类、图像编辑、超分辨率、分割等）
- CLI 浏览目录、查看性能与数值评估结果、下载可部署模型资产
- 支持量化（w8a8）、多运行时格式导出，并在云端托管 Qualcomm 真机上 profile 与 evaluate
- 提供本地 PyTorch CPU/GPU 推理演示与云端设备加速推理演示

## 适用场景

- 为 Snapdragon 手机/IoT/汽车/X Elite 平台准备可部署的模型资产
- 在云端托管的 Qualcomm 真机上测量模型延迟与评估精度
- 查看本地 PyTorch 端到端推理示例学习前后处理

## 场景标签

`模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: The Qualcomm® AI Hub Models are a collection of
> L9: state-of-the-art machine learning models optimized for deployment on Qualcomm® devices.
> L91: 4. **Profile** the compiled model on a real device in the cloud (see: Profiling Models on AI Hub Workbench).
> L115: # Use PyTorch to predict and draw bounding boxes on the provided image.

## 星数曲线

```mermaid
xychart-beta
    title "qualcomm/ai-hub-models 星数(近 20 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1259 --> 1288
    line [1261, 1262, 1263, 1264, 1265, 1267, 1269, 1270, 1272, 1270, 1273, 1277, 1278, 1280, 1282, 1283, 1284, 1285, 1286, 1286]
```

2026-11-13 1,261 → 2026-12-12 1,286（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `0c5a653f077a` · [字段定义](../../DATASET.md)*
