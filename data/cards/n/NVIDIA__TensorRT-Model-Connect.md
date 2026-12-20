# NVIDIA/TensorRT-Model-Connect

⭐ 315 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/NVIDIA/TensorRT-Model-Connect) · [官网](https://nvidia.github.io/TensorRT-Model-Connect/) · 组织维护

**两命令将 PyTorch/HuggingFace 模型构建为 TensorRT 端到端推理 bundle**

NVIDIA 出品的 C++ AI 模型参考实现集合，构建于 TensorRT 之上。用户从支持的 Hugging Face 或本地 PyTorch checkpoint 出发，跳过中间 ONNX 导出步骤直接构建 TensorRT 引擎，产出版本化 .bundle 工件，可在 Python 构建环境与原生 C++ 任务 API（文本生成、转录、图像/视频生成、分割、嵌入、预测）间通用。由 agentic 工作流持续添加新模型支持。当前处于 Public Preview，API、范围与方向可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 两条命令从 HuggingFace 模型生成 TensorRT 推理 bundle，无需 ONNX 中间导出
- 同一 bundle 可在 Python 与 C++ 任务 API 中使用
- agentic 工作流持续接入新模型，提供私有模型教程指导编码 agent 完成部署
- 模型家族自有的 builder、运行时流水线、辅助内核与验证契约可作修改蓝本

## 适用场景

- 快速探索和评估模型在 TensorRT 上的覆盖范围
- 将私有 PyTorch 模型部署为 TensorRT 端到端推理
- 以 C++ 任务 API 集成文本生成、转录、分割等任务
- 为添加新模型家族提供参考实现与定制蓝本

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L55: **TensorRT Model Connect is an extensive collection of AI Model reference implementations in C++, on top of NVIDIA 
> L70: - Start from a supported Hugging Face or local checkpoint and build TensorRT

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/TensorRT-Model-Connect 星数(近 16 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 296 --> 316
    line [297, 298, 299, 300, 301, 303, 305, 306, 307, 308, 309, 311, 312, 313, 315, 315]
```

2026-11-21 297 → 2026-12-20 315（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1081debd0c24` · [字段定义](../../DATASET.md)*
