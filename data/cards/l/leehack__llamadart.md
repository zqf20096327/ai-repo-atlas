# leehack/llamadart

⭐ 97 · Dart · MIT · 推送 2026-12-21 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**Flutter/Dart 开发者的设备端 LLM 推理统一 API 库**

为 Flutter 与 Dart 应用提供设备端 LLM 推理的 pub 包：GGUF 模型路由到 llama.cpp，.litertlm 包路由到 LiteRT-LM，覆盖 Android/iOS/macOS/Linux/Windows 与实验性 Web。提示词留在设备上，无推理服务器与 API key，原生目标下载模型后可离线运行。功能包括流式多轮对话、并行生成、采样器控制、JSON Schema 结构化输出、工具调用、多模态、嵌入与重排、语音转写与合成、图像生成（预览）、LoRA 适配器与控制向量；加载构建钩子自动下载预编译原生运行时，无需 C++ 工具链。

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

- 统一 API 将 GGUF 路由到 llama.cpp、.litertlm 路由到 LiteRT-LM，覆盖六平台
- 无推理服务器与 API key，原生目标下载模型后可离线运行
- 结构化输出、工具调用、嵌入/RAG、语音转写与 TTS、图像生成（预览）
- 构建钩子下载预编译原生运行时，无需 C++ 工具链

## 适用场景

- 在 Flutter 应用中离线集成多模态 LLM 聊天
- 为 Dart 应用接入嵌入与重排以搭建本地 RAG
- 在浏览器内通过 WebGPU 运行 GGUF 模型的实验性场景
- 用 Qwen3-ASR 等模型做设备端语音转写

## 场景标签

`推理引擎` `RAG` `语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L9: **Run LLMs on the user's device from Flutter and Dart, with one API.**
> L11: `llamadart` runs GGUF models through llama.cpp and `.litertlm` bundles through
> L16:  Your Flutter or Dart app calls one llamadart API. llamadart routes GGUF models to llama.cpp and .litertlm bundles 

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-22"]
    y-axis "stars" 91 --> 98
    line [92, 93, 94, 95, 97, 97]
```

2026-11-23 92 → 2026-12-22 97（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `293aa680f950` · [字段定义](../../DATASET.md)*
