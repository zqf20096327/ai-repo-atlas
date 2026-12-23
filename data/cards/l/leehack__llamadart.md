# leehack/llamadart

⭐ 97 · Dart · MIT · 推送 2026-12-22 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**Dart/Flutter 应用的端侧 LLM 推理统一 API 库**

llamadart 是一个 Dart/Flutter 包，把 GGUF 模型路由到 llama.cpp、`.litertlm` 包路由到 LiteRT-LM，覆盖 Android、iOS、macOS、Linux、Windows 与 Web（实验性）。推理完全在本机进行，无需推理服务器和 API key，原生平台模型下载后可离线运行。功能包括流式多轮对话、并行生成、采样器控制、JSON 约束输出、工具调用、多模态输入、语音转写与合成、嵌入与重排序（RAG）、LoRA 适配器切换与图像生成（预览）。构建钩子自动下载预编译原生运行时，无需 C++ 工具链。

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

- 单一 API 路由 GGUF（llama.cpp）与 .litertlm（LiteRT-LM）两种模型格式
- 支持结构化 JSON 输出、工具调用、嵌入/重排序与多模态输入
- 语音：整文件与实时转写（Qwen3-ASR、Voxtral、Granite Speech）及文本转语音
- 构建钩子下载预编译原生运行时，无需 C++ 工具链

## 适用场景

- 在 Flutter 应用中离线运行聊天与文本生成
- 为应用添加本地嵌入检索与 RAG 能力
- 在浏览器中通过 WebGPU 加载 GGUF 模型
- 用本地模型驱动带工具调用的编码 agent

## 场景标签

`推理引擎` `RAG` `语音识别` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L9: **Run LLMs on the user's device from Flutter and Dart, with one API.**
> L11: `llamadart` runs GGUF models through llama.cpp and `.litertlm` bundles through
> L16:  Your Flutter or Dart app calls one llamadart API. llamadart routes GGUF models to llama.cpp and .litertlm bundles 

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-23"]
    y-axis "stars" 91 --> 98
    line [92, 93, 94, 95, 97, 97]
```

2026-11-24 92 → 2026-12-23 97（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `888d1cbcb675` · [字段定义](../../DATASET.md)*
