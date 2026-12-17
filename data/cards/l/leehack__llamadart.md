# leehack/llamadart

⭐ 97 · Dart · MIT · 推送 2026-12-17 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**Flutter/Dart 端侧运行本地 LLM 的统一 API 库**

面向 Flutter 与 Dart 开发者的端侧 LLM 推理库：通过封装 llama.cpp 与 LiteRT-LM 双后端，在 Android/iOS/macOS/Linux/Windows/Web 上以同一套 API 运行 GGUF 与 .litertlm 模型。推理完全在设备本地进行，无推理服务器、无 API key。提供流式生成、JSON 结构化输出、工具调用、多模态输入、语音转写/合成、文生图（预览）、LoRA 适配器与嵌入向量等能力，构建钩子自动下载预编译原生运行时，无需 C++ 工具链。Web 支持为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套 API 路由 GGUF（llama.cpp）与 .litertlm（LiteRT-LM）双运行时
- 支持结构化输出、工具调用、多模态、语音转写/合成与图像生成
- JSON Schema 约束的结构化输出与决策模型（类型化是非/选择题回答）
- 构建钩子下载预编译原生运行时，无需 C++ 工具链

## 适用场景

- 在 Flutter 应用中离线运行聊天、RAG 或语音功能
- 为 Dart 应用接入本地模型的工具调用与 JSON 结构化输出
- 通过 WebGPU 在浏览器中运行实验性模型推理
- 在端侧部署嵌入与重排序实现本地检索

## 场景标签

`推理引擎` `多模态` `语音识别` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: **Run LLMs on the user's device from Flutter and Dart, with one API.**
> L11: `llamadart` runs GGUF models through llama.cpp and `.litertlm` bundles through
> L16:  Your Flutter or Dart app calls one llamadart API. llamadart routes GGUF models to llama.cpp and .litertlm bundles 

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-27", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 91 --> 98
    line [92, 93, 94, 95, 97, 97]
```

2026-11-18 92 → 2026-12-17 97（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c76ce4d11383` · [字段定义](../../DATASET.md)*
