# qualcomm/ai-hub-models

⭐ 1,285 · Python · BSD-3-Clause · 推送 2026-12-04 · [GitHub](https://github.com/qualcomm/ai-hub-models) · [官网](https://aihub.qualcomm.com/models) · 组织维护

**为 Qualcomm 设备部署优化的机器学习模型集合**

面向高通设备部署的模型集合：按生成式 AI（文本/图像生成）与计算机视觉（分类、编辑、超分、分割等）类别编目模型，提供 CLI 浏览目录、下载可部署资产（TFLite/ONNX/QNN 等运行时格式）。通过 Qualcomm AI Hub Workbench 在云端托管的真机上进行量化、编译、性能剖析与评估，也可经 PyTorch 在本地 CPU/GPU 运行端到端示例。以 PyPI 包分发，支持 Python 3.10-3.13；编译与真机剖析需配置 Qualcomm ID 与 API token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 qai-hub-models CLI 浏览模型目录并下载可部署资产
- 经 AI Hub Workbench 在云端真机上完成量化、编译、剖析与评估
- 支持 Qualcomm AI Engine Direct、LiteRT、ONNX 三类目标运行时
- 覆盖生成式 AI 与计算机视觉两大类模型（Llama、Qwen、Stable Diffusion、MobileNet 等）

## 适用场景

- 查找并下载针对高通芯片优化的模型资产用于端侧部署
- 在云托管的高通真机上测量模型的延迟与内存表现
- 通过端到端示例（含前后处理）了解模型完整用法

## 场景标签

`图像生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L8: The Qualcomm® AI Hub Models are a collection of
> L9: state-of-the-art machine learning models optimized for deployment on Qualcomm® devices.
> L61: All models in our directory can be compiled and profiled on a hosted

## 星数曲线

```mermaid
xychart-beta
    title "qualcomm/ai-hub-models 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1256 --> 1287
    line [1258, 1260, 1261, 1262, 1263, 1264, 1265, 1267, 1269, 1270, 1272, 1270, 1273, 1277, 1278, 1280, 1282, 1283, 1284, 1285, 1285]
```

2026-11-08 1,258 → 2026-12-08 1,285（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `efe5d4c76adf` · [字段定义](../../DATASET.md)*
