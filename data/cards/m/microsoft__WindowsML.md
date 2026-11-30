# microsoft/WindowsML

⭐ 55 · C# · MIT · 推送 2026-11-24 · [GitHub](https://github.com/microsoft/WindowsML) · [官网](https://aka.ms/winml) · 组织维护

**Windows 本地 AI 推理框架：开发者在本地硬件运行模型**

Windows ML 是微软提供的 Windows 本地 AI 推理框架，基于 ONNX Runtime，支持在 CPU、GPU、NPU 上加速执行 ONNX 模型，执行提供程序由 Windows 安装和维护。提供 Runtime API、Task API 与 Windows ML Server 三层接口，示例覆盖 ONNX/GGUF 模型加载、文本生成、语音识别，服务器示例提供 OpenAI 兼容端点。面向 Windows 应用开发者，通过 NuGet 包分发，仓库含样例、文档与开发者工具；需 Windows 平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 ONNX Runtime，支持 CPU/GPU/NPU 硬件加速推理
- 执行提供程序由 Windows 安装并保持更新，应用无需捆绑
- Runtime/Task/Server 三层 API，Server 提供 OpenAI 兼容端点
- 支持 PyTorch、TensorFlow、scikit-learn 等模型转 ONNX 后使用

## 适用场景

- 在 Windows 应用中本地运行 ONNX 模型推理
- 在 Copilot+ PC 的 NPU 上部署加速 AI 功能
- 通过本地 OpenAI 兼容端点服务文本生成/语音识别模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: Windows ML is the unified and high-performance local AI inferencing framework for Windows, powered by ONNX Runtime. 
> L12: Windows ML is Microsoft's recommended local AI inferencing framework for Windows — the official, Windows-native way
> L48: |Server|Serve a local model through an OpenAI-compatible endpoint, with C++, C#, and Python clients.|

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/WindowsML 星数(近 11 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-30"]
    y-axis "stars" 44 --> 56
    line [46, 45, 48, 49, 46, 51, 52, 53, 54, 55, 55]
```

2026-10-28 46 → 2026-11-30 55（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `dc680c0b0175` · [字段定义](../../DATASET.md)*
