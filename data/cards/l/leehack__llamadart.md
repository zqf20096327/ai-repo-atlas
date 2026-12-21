# leehack/llamadart

⭐ 97 · Dart · MIT · 推送 2026-12-20 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**为 Flutter/Dart 应用提供设备端离线 LLM 推理的库**

llamadart 是一个 pub 包，让 Flutter 与 Dart 应用通过统一 API 在用户设备上运行 LLM：GGUF 模型路由到 llama.cpp，`.litertlm` 包路由到 LiteRT-LM，覆盖 Android/iOS/macOS/Linux/Windows 及实验性 Web。提示词留在设备本地，无推理服务器与 API key，原生平台模型下载后离线可用。功能包括流式生成、多轮 ChatSession、结构化输出、工具调用、多模态输入、嵌入/RAG、语音转录与图像生成预览。构建钩子自动下载预编译原生运行时，无需 C++ 工具链。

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

- GGUF 走 llama.cpp、.litertlm 走 LiteRT-LM 的统一 API 路由
- 流式生成、多轮 ChatSession、JSON schema 约束输出与工具调用
- 多模态输入、嵌入/重排（RAG）、语音转录与文生图（Preview）
- 构建钩子下载预编译原生运行时，无需 C++ 工具链

## 适用场景

- Flutter 应用内集成设备端离线聊天与文本生成
- 基于嵌入向量在本地做检索增强（RAG）
- 移动端多模态应用：图像/音频输入与 OCR
- 浏览器端 WebGPU 加载 GGUF 模型的实验性场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: **Run LLMs on the user's device from Flutter and Dart, with one API.**
> L16:  Your Flutter or Dart app calls one llamadart API. llamadart routes GGUF models to llama.cpp and .litertlm bundles 
> L24: |Sampler controls|Typical-p, top-n-sigma, XTC, dynamic temperature, Mirostat, DRY and logit bias on capable llama.c

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-21"]
    y-axis "stars" 91 --> 98
    line [92, 93, 94, 95, 97, 97]
```

2026-11-22 92 → 2026-12-21 97（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9549a82c8f61` · [字段定义](../../DATASET.md)*
