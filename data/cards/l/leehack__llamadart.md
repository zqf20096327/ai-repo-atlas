# leehack/llamadart

⭐ 100 · Dart · MIT · 推送 2026-12-30 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**Flutter/Dart 开发者的设备端 LLM 推理库**

llamadart 是一个 pub.dev 的 Dart/Flutter 包，把 GGUF 模型路由到 llama.cpp、.litertlm 包路由到 LiteRT-LM，在 Android、iOS、macOS、Linux、Windows 和 Web 上以统一 API 运行设备端推理。推理在用户设备上进行，无推理服务器、无需 API key，模型下载后原生端无需网络。提供流式生成、多轮 ChatSession、JSON schema 结构化输出、工具调用、多模态输入、语音转写、嵌入与 LoRA 适配器等能力；各平台支持的运行时与后端不同，需通过 engine.capabilities 检查。Web 支持为实验性。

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

- 统一 API 将 GGUF 路由到 llama.cpp、.litertlm 路由到 LiteRT-LM
- 设备端推理：无推理服务器、无需 API key、下载模型后原生端无需网络
- 结构化输出、工具调用、嵌入/RAG、语音转写与图像生成（Preview）
- 无 C++ 工具链要求，构建钩子首次构建时下载预编译原生运行时

## 适用场景

- 在 Flutter 应用中离线运行聊天与文本生成
- 为 Flutter 应用添加 OCR、语音转写或图像生成
- 用嵌入与重排序在设备端做检索（RAG）
- 在浏览器中以 WebGPU 加载 GGUF 模型对话

## 场景标签

`推理引擎` `RAG` `语音识别` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: **Run LLMs on the user's device from Flutter and Dart, with one API.**
> L11: `llamadart` runs GGUF models through llama.cpp and `.litertlm` bundles through
> L12: LiteRT-LM on Android, iOS, macOS, Linux, Windows and the web. Prompts stay on

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 92 --> 101
    line [93, 94, 95, 97, 98, 99, 100, 100]
```

2026-12-02 93 → 2026-12-31 100（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3012ec07a3d9` · [字段定义](../../DATASET.md)*
