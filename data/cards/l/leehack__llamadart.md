# leehack/llamadart

⭐ 98 · Dart · MIT · 推送 2026-12-23 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**Dart/Flutter 开发者的端侧本地 LLM 推理库**

以单一 Dart API 封装端侧 LLM 推理：GGUF 模型路由到 llama.cpp，.litertlm 包路由到 LiteRT-LM，覆盖 Android、iOS、macOS、Linux、Windows 与 Web（实验性）。提示词留在设备本地，无推理服务器、无需 API key。功能包括流式生成、结构化 JSON 输出、工具调用、多模态输入、语音转录与合成、嵌入/重排序（RAG）、图像生成（预览）与 LoRA 适配器。构建时通过 build hook 下载预编译原生运行时，无需 C++ 工具链。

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

- 统一 API：GGUF 走 llama.cpp，.litertlm 走 LiteRT-LM，六平台运行
- 支持工具调用、结构化 JSON 输出、嵌入/重排序与多模态输入
- 语音转录与合成、图像生成（预览）、LoRA 适配器热切换
- 构建 hook 下载预编译原生运行时，无需 C++ 工具链

## 适用场景

- 在 Flutter 应用中离线运行本地 LLM 对话
- 端侧实现嵌入检索与 RAG
- 移动端本地语音转录与文本转语音
- 端侧多模态（图像 OCR、视频输入）推理

## 场景标签

`推理引擎` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: **Run LLMs on the user's device from Flutter and Dart, with one API.**
> L11: `llamadart` runs GGUF models through llama.cpp and `.litertlm` bundles through
> L12: LiteRT-LM on Android, iOS, macOS, Linux, Windows and the web. Prompts stay on

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-24"]
    y-axis "stars" 91 --> 99
    line [92, 93, 94, 95, 97, 98]
```

2026-11-25 92 → 2026-12-24 98（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `200269db2d62` · [字段定义](../../DATASET.md)*
