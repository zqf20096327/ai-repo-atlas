# NVIDIA/TensorRT-Model-Connect

⭐ 317 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/NVIDIA/TensorRT-Model-Connect) · [官网](https://nvidia.github.io/TensorRT-Model-Connect/) · 组织维护

**将 Hugging Face PyTorch 模型两命令部署为 TensorRT 推理**

NVIDIA 出品的 C++ TensorRT 模型参考实现集合：从支持的 Hugging Face 或本地 checkpoint 出发，跳过中间 ONNX 导出步骤直接构建 TensorRT 引擎，产出带版本号的 .bundle 工件，供 C++ 任务 API 调用文本生成、转录、图像视频生成、分割、嵌入、预测等任务。内置 agentic 工作流持续新增模型支持，另提供 AI coding agent 驱动的源码构建快速上手路径。项目处于公开预览阶段，API 与方向可能变更，用户需自行信任所提供的 checkpoint 与本地环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 两命令完成 PyTorch 模型到 TensorRT 端到端推理部署
- 同一 .bundle 工件可在 Python 构建环境与原生 C++ 任务 API 间复用
- agentic 工作流持续接入新模型
- 跳过 ONNX 导出步骤直接构建 TensorRT 引擎，支持可选 TensorRT-RTX 执行

## 适用场景

- 快速探索与评估模型在 TensorRT 上的广泛覆盖
- 将 Hugging Face 模型构建为 C++ 推理任务
- 为私有 PyTorch 模型定制部署并对照 PyTorch 校验结果

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Deploy supported Hugging Face models for end-to-end TensorRT inference in just two commands.
> L55: **TensorRT Model Connect is an extensive collection of AI Model reference implementations in C++, on top of NVIDIA 
> L74:  video generation, segmentation, embedding, and forecasting.

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/TensorRT-Model-Connect 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 298 --> 317
    line [299, 300, 301, 303, 305, 306, 307, 308, 309, 311, 312, 313, 315, 316, 316]
```

2026-11-25 299 → 2026-12-24 316（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `fb4534ee46dd` · [字段定义](../../DATASET.md)*
