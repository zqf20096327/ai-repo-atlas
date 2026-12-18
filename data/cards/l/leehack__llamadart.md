# leehack/llamadart

⭐ 97 · Dart · MIT · 推送 2026-12-18 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**面向 Dart/Flutter 开发者的设备端 LLM 推理库**

llamadart 是一个 Dart/Flutter 包，将 GGUF 模型路由到 llama.cpp，将 .litertlm 包路由到 LiteRT-LM，在 Android、iOS、macOS、Linux、Windows 和 Web 上以统一 API 运行。提示在设备本地处理，无推理服务器、无 API key，原生目标下载模型后无需网络。提供流式生成、多轮会话、JSON Schema 约束输出、工具调用、多模态输入、嵌入/RAG、语音转写与生成、图像生成（Preview）、LoRA 适配器等能力；不支持的运行时与平台组合抛出 LlamaUnsupportedException。Web 支持为实验性。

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

- GGUF 走 llama.cpp、.litertlm 走 LiteRT-LM 的双运行时路由，统一一套 Dart API
- 支持结构化输出、工具调用、多模态输入、嵌入/RAG、语音转写与图像生成
- 构建钩子自动下载预编译原生运行时，无需 C++ 工具链
- 提供 dart run llamadart:doctor 诊断桌面配置

## 适用场景

- 在 Flutter 应用中离线运行本地 LLM 聊天与文本生成
- 为移动/桌面/网页应用接入嵌入检索与 RAG 流程
- 在设备端实现语音转写与图像生成功能
- 通过本地 OpenAI 兼容 HTTP API 对外提供流式推理服务

## 场景标签

`推理引擎` `RAG` `语音识别` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: **Run LLMs on the user's device from Flutter and Dart, with one API.**
> L11: `llamadart` runs GGUF models through llama.cpp and `.litertlm` bundles through
> L12: LiteRT-LM on Android, iOS, macOS, Linux, Windows and the web. Prompts stay on
> L16:  Your Flutter or Dart app calls one llamadart API. llamadart routes GGUF models to llama.cpp and .litertlm bundles 

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-27", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-18"]
    y-axis "stars" 91 --> 98
    line [92, 93, 94, 95, 97, 97]
```

2026-11-19 92 → 2026-12-18 97（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `eb760f1ce7da` · [字段定义](../../DATASET.md)*
