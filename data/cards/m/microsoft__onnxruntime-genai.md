# microsoft/onnxruntime-genai

⭐ 16 · C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/microsoft/onnxruntime-genai) · 组织维护

**开发者在设备端用 ONNX Runtime 运行生成式 AI 模型的 API 库**

基于 ONNX Runtime 的生成式 AI 推理库，实现完整生成循环：预处理与后处理、ONNX 推理、logits 处理、搜索与采样、KV cache 管理，以及支持工具调用的语法约束。支持多模型架构与多语言 API（Python/C#/C++/Java），覆盖 CPU、CUDA、DirectML、OpenVINO、QNN 等硬件加速路径，运行于 Linux/Windows/Mac/Android。被 Foundry Local、Windows ML 和 VS Code AI Toolkit 使用。提供 pip 安装包，Java/Objective-C 需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 ONNX 模型的完整生成循环（预处理、采样、KV cache 管理）
- 支持 Python/C#/C++/Java API 与 x86/x64/arm64 架构
- 硬件加速覆盖 CPU、CUDA、DirectML、TRT-RTX、OpenVINO、QNN、WebGPU
- 支持 Multi-LoRA、连续解码与约束解码

## 适用场景

- 在 Windows/Android 等设备端本地运行 LLM
- 将 ONNX 格式模型集成到 C#/C++ 应用中做推理
- 用 Phi、Llama、Qwen 等架构的 ONNX 模型开发应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: Run generative AI models with ONNX Runtime. This API gives you an easy, flexible and performant way of running LLMs
> L13: ONNX Runtime GenAI powers Foundry Local, Windows ML, and the Visual Studio Code AI Toolkit.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/onnxruntime-genai 星数(近 16 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-29"]
    y-axis "stars" 0 --> 1272
    line [1144, 1146, 1147, 1148, 1144, 1153, 1155, 1156, 1157, 1158, 11, 13, 14, 15, 16, 16]
```

2026-10-27 1,144 → 2026-12-29 16（-1,128）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4ed5164f3c48` · [字段定义](../../DATASET.md)*
