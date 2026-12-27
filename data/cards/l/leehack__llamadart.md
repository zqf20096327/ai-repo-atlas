# leehack/llamadart

⭐ 99 · Dart · MIT · 推送 2026-12-26 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**给 Flutter/Dart 开发者在端侧运行 LLM 的统一 API 库**

llamadart 是 Dart/Flutter 包，通过一个 API 在 Android、iOS、macOS、Linux、Windows 与 Web 上运行 GGUF 模型（llama.cpp 后端）与 .litertlm 包（LiteRT-LM 后端）。提示词留在设备本地，无推理服务器与 API key，原生平台模型下载后无需联网。功能覆盖流式生成、多轮会话、结构化输出、工具调用、多模态输入、嵌入与重排、语音转写/合成、图像生成（Preview）、LoRA 适配器等。Web 支持为实验性；构建钩子自动下载预编译原生运行时，无需 C++ 工具链。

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

- 一个 API 同时路由 GGUF（llama.cpp）与 .litertlm（LiteRT-LM）两类模型
- 覆盖聊天、结构化输出、工具调用、嵌入/RAG、语音、图像生成等多种能力
- 模型文件保存在设备本地，无推理服务器与 API key
- engine.capabilities 查询能力，不支持组合抛 LlamaUnsupportedException

## 适用场景

- 在 Flutter 应用中离线运行本地 LLM 对话
- 用嵌入与重排构建端侧 RAG 检索
- 在移动/桌面应用中做语音转写与文生图
- 为端侧模型构建带工具调用的 Agent

## 场景标签

`推理引擎` `RAG` `语音识别` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: **Run LLMs on the user's device from Flutter and Dart, with one API.**
> L11: `llamadart` runs GGUF models through llama.cpp and `.litertlm` bundles through
> L16:  Your Flutter or Dart app calls one llamadart API. llamadart routes GGUF models to llama.cpp and .litertlm bundles 

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 92 --> 100
    line [93, 94, 95, 97, 98, 99, 99]
```

2026-11-28 93 → 2026-12-27 99（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6f5dcc5d41a5` · [字段定义](../../DATASET.md)*
