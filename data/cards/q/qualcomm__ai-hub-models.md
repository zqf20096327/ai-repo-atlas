# qualcomm/ai-hub-models

⭐ 1,288 · Python · BSD-3-Clause · 推送 2026-12-16 · [GitHub](https://github.com/qualcomm/ai-hub-models) · [官网](https://aihub.qualcomm.com/models) · 组织维护

**为 Qualcomm 设备提供部署就绪的优化机器学习模型集合**

Qualcomm 官方维护的模型仓库，收录生成式 AI（文生图、文本生成）与计算机视觉（分类、编辑、超分等）模型，均针对 Qualcomm 设备做延迟/内存优化。提供 CLI 浏览目录、下载 tflite/ONNX/QNN 等可部署资产；经 AI Hub Workbench（需 API token）完成量化、编译、云端真机 profiling 与数值评估；另含 Python 端到端示例应用。使用依赖 Qualcomm ID 注册与云端服务。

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

- CLI 支持浏览目录、查看性能/评估结果、下载 tflite/ONNX 等可部署资产
- 通过 AI Hub Workbench 云端真机完成量化、编译、profiling 与 evaluate
- 模型附带 torch/numpy 编写的 Python 预/后处理示例应用
- 目录覆盖 Llama/Qwen/Gemma 等文本生成模型与 ResNet/MobileNet 等视觉模型

## 适用场景

- 为 Snapdragon 手机/PC/IoT 设备导出可部署的模型资产
- 在云端 Qualcomm 真机上评估模型精度与时延
- 参考 Python 示例搭建端到端推理应用

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L8: The Qualcomm® AI Hub Models are a collection of
> L49: qai-hub-models fetch mobilenet_v2 --runtime tflite --precision float # download a deployable asset
> L87: Export and evaluate use _Qualcomm® AI Hub Workbench_ to:

## 星数曲线

```mermaid
xychart-beta
    title "qualcomm/ai-hub-models 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1263 --> 1290
    line [1265, 1267, 1269, 1270, 1272, 1270, 1273, 1277, 1278, 1280, 1282, 1283, 1284, 1285, 1286, 1288, 1288]
```

2026-11-18 1,265 → 2026-12-17 1,288（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `daa2743316eb` · [字段定义](../../DATASET.md)*
