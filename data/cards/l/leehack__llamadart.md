# leehack/llamadart

⭐ 97 · Dart · MIT · 推送 2026-12-22 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**Dart/Flutter 应用在设备端本地运行 LLM 的统一推理库**

为 Flutter 与 Dart 应用提供设备端 LLM 推理的 pub 包：GGUF 模型路由到 llama.cpp，.litertlm 包路由到 LiteRT-LM，覆盖 Android、iOS、macOS、Linux、Windows 与 Web（实验性）。提示词留在设备上，无推理服务器与 API key。功能包括流式生成、多轮会话、JSON schema 约束输出、工具调用、多模态输入、语音转写、嵌入与重排、图像生成、LoRA 适配器等；构建钩子自动下载预编译原生运行时，无需 C++ 工具链。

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

- 单一代码调用多种运行时：GGUF 走 llama.cpp，.litertlm 走 LiteRT-LM
- 设备端推理：无服务器、无 API key，模型下载后原生平台无需网络
- 支持流式生成、结构化输出、工具调用、多模态输入、语音转写与图像生成
- 并行生成共享 llama.cpp 上下文与解码批次（仅原生平台）

## 适用场景

- Flutter/Dart 应用内置离线聊天与文本生成
- 在移动端实现语音转写、OCR 或多模态识别
- 构建本地 RAG：设备端嵌入向量用于检索
- 开发带工具调用的端侧 coding agent（如 TUI agent 示例）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: **Run LLMs on the user's device from Flutter and Dart, with one API.**
> L11: `llamadart` runs GGUF models through llama.cpp and `.litertlm` bundles through
> L12: LiteRT-LM on Android, iOS, macOS, Linux, Windows and the web. Prompts stay on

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `666f159b6115` · [字段定义](../../DATASET.md)*
