# leehack/llamadart

⭐ 100 · Dart · MIT · 推送 2026-12-31 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**Flutter/Dart 开发者的端侧 LLM 推理库**

为 Flutter 与 Dart 应用提供的端上大模型推理库：通过统一 API 将 GGUF 模型路由到 llama.cpp，将 .litertlm 包路由到 LiteRT-LM，覆盖 Android、iOS、macOS、Linux、Windows 与 Web。推理全部留在设备上，无推理服务器、无需 API key。提供流式生成、结构化输出、工具调用、嵌入、语音转写与图像生成等能力，构建时下载预编译原生运行时，无需 C++ 工具链。Web 支持为实验性。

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

- 统一 API 同时接入 llama.cpp（GGUF）与 LiteRT-LM（.litertlm）两套运行时
- 支持流式生成、结构化输出、工具调用、嵌入/RAG、语音转写与图像生成
- 构建钩子自动下载预编译原生运行时，无需 C++ 工具链
- 原生平台模型下载一次后可离线运行

## 适用场景

- 在 Flutter 应用中离线运行聊天与文本生成模型
- 为移动端应用加入本地语音转写或多模态输入
- 在设备端实现嵌入检索与 RAG 功能

## 场景标签

`推理引擎` `语音识别` `图像生成` `RAG` · 领域:内容生成

## 证据(README 行号)

> L9: **Run LLMs on the user's device from Flutter and Dart, with one API.**
> L11: `llamadart` runs GGUF models through llama.cpp and `.litertlm` bundles through
> L62: ```yaml

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 92 --> 101
    line [93, 94, 95, 97, 98, 99, 100, 100]
```

2026-12-03 93 → 2027-01-01 100（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f93d166aa794` · [字段定义](../../DATASET.md)*
