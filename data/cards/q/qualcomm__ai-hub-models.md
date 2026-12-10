# qualcomm/ai-hub-models

⭐ 1,286 · Python · BSD-3-Clause · 推送 2026-12-10 · [GitHub](https://github.com/qualcomm/ai-hub-models) · [官网](https://aihub.qualcomm.com/models) · 组织维护

**面向 Qualcomm 设备部署的优化 ML 模型集合与导出工具**

高通官方维护的机器学习模型库，收录生成式 AI（图像/文本生成）与计算机视觉（分类、分割、超分、图像编辑等）模型，均针对 Qualcomm 设备做性能优化。通过 qai-hub-models CLI 浏览目录、下载可部署资产（tflite/onnx 等），并借助 AI Hub Workbench 在云端真机上完成量化、编译、性能分析与评估；也支持本地 PyTorch CPU/GPU 推理演示。部署目标限定 Qualcomm 芯片与设备。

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

- 提供 CLI 浏览模型目录、下载 tflite/ONNX 等可部署资产
- 通过 AI Hub Workbench 在云端 Qualcomm 真机上量化/编译/评估模型
- 每个模型附带 Python 端到端 demo（前处理+推理+后处理）
- 覆盖 NPU/GPU/CPU 多计算单元与 FP32/FP16/INT8 精度

## 适用场景

- 为 Snapdragon 手机/IoT/汽车平台选取并导出可部署模型
- 在云端真机上获取模型延迟与内存数据后再集成到应用
- 本地用 PyTorch 跑通模型 demo 验证效果

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L8: The Qualcomm® AI Hub Models are a collection of
> L9: state-of-the-art machine learning models optimized for deployment on Qualcomm® devices.
> L49: qai-hub-models fetch mobilenet_v2 --runtime tflite --precision float # download a deployable asset

## 星数曲线

```mermaid
xychart-beta
    title "qualcomm/ai-hub-models 星数(近 20 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10"]
    y-axis "stars" 1258 --> 1288
    line [1260, 1261, 1262, 1263, 1264, 1265, 1267, 1269, 1270, 1272, 1270, 1273, 1277, 1278, 1280, 1282, 1283, 1284, 1285, 1286]
```

2026-11-11 1,260 → 2026-12-10 1,286（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1a474588a911` · [字段定义](../../DATASET.md)*
