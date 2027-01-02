# microsoft/Olive

⭐ 120 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/microsoft/Olive) · [官网](https://microsoft.github.io/Olive/) · 组织维护

**微软的 ONNX Runtime 模型优化工具：微调/量化/压缩模型**

面向 ONNX Runtime 的模型优化工具包：输入模型与目标硬件，在精度、延迟等约束下自动组合量化（如 GPTQ）、图捕获与图优化等技术，输出适用于云端或边缘推理的 ONNX 模型。支持微调、转换、量化与优化流程，提供 CLI 与 Notebook 用法，内置对 Llama、Phi、Qwen、Gemma 等常见架构的开箱优化，其他架构可通过 io_config 配置。示例演示从 Hugging Face 获取模型并量化为 int4，随后在 ONNX Runtime 上推理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- olive optimize 自动完成模型获取、GPTQ int4 量化、ONNX 图捕获与优化
- 支持 CPU、GPU 与 NPU 目标硬件
- 开箱支持 Llama、Phi、Qwen、Gemma 等架构，其他架构可经 io_config 配置
- 提供 CLI 与 Jupyter Notebook 两种使用方式

## 适用场景

- 把 Hugging Face 模型量化为 int4 后部署到边缘设备
- 在 NPU/GPU 上优化模型以满足延迟与精度约束
- 微调并优化小语言模型（如 DeepSeek R1）

## 场景标签

`模型量化` `微调` · 领域:训练与推理

## 证据(README 行号)

> L6: ## AI Model Optimization Toolkit for the ONNX Runtime
> L10: Given a model and targeted hardware, Olive (abbreviation of **O**nnx **LIVE**) composes the best suitable optimizat

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Olive 星数(近 19 点)"
    x-axis ["2026-10-24", "2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-18", "2026-11-20", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 2654
    line [2402, 2403, 2404, 2405, 2406, 2409, 2402, 2409, 2411, 2413, 2414, 2415, 2414, 25, 70, 92, 118, 120, 120]
```

2026-10-24 2,402 → 2027-01-02 120（-2,282）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3ef84f949619` · [字段定义](../../DATASET.md)*
