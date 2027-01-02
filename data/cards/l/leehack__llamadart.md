# leehack/llamadart

⭐ 100 · Dart · MIT · 推送 2027-01-01 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**Flutter/Dart 开发者在设备端本地运行 LLM 的统一 API 库**

面向 Flutter 与 Dart 应用的设备端 LLM 推理库：通过统一 API 将 GGUF 模型路由到 llama.cpp、`.litertlm` 包路由到 LiteRT-LM，覆盖 Android/iOS/macOS/Linux/Windows 及实验性 Web。提供流式生成、多轮 ChatSession、结构化 JSON 输出、工具调用、嵌入与重排序、语音转写与合成、图像生成、LoRA 适配器等功能。提示词保留在设备上，无需推理服务器或 API key，原生平台下载模型后可离线运行。通过 pub.dev 安装，构建钩子自动下载预编译原生运行时，无需 C++ 工具链。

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

- 统一 API 下路由 GGUF 到 llama.cpp、.litertlm 到 LiteRT-LM，覆盖六大平台
- 结构化 JSON 输出、工具调用、嵌入/重排序（RAG）、LoRA 适配器热切换
- 语音转写与 TTS、图像生成（stable-diffusion-native/WebGPU/Metal）、多模态输入
- 并行生成共享 llama.cpp context；Web 走 WebGPU/WASM（实验性）

## 适用场景

- 在 Flutter 应用里离线运行本地大模型聊天
- 为设备端应用添加嵌入检索（RAG）能力
- 在移动端做语音转写、OCR 或文本到图像生成
- 本地起一个 OpenAI 兼容的 HTTP 推理服务

## 场景标签

`推理引擎` `图像生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L9: **Run LLMs on the user's device from Flutter and Dart, with one API.**
> L11: `llamadart` runs GGUF models with llama.cpp and `.litertlm` bundles with
> L16:  Your Flutter or Dart app calls one llamadart API. llamadart routes GGUF models to llama.cpp and .litertlm bundles 

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 92 --> 101
    line [93, 94, 95, 97, 98, 99, 100, 100]
```

2026-12-04 93 → 2027-01-02 100（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7e939f006bc8` · [字段定义](../../DATASET.md)*
