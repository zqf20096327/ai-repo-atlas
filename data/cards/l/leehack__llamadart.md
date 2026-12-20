# leehack/llamadart

⭐ 97 · Dart · MIT · 推送 2026-12-19 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**Flutter/Dart 开发者在设备端离线运行 LLM 的统一 API 库**

llamadart 是面向 Dart 与 Flutter 的设备端 LLM 推理库：GGUF 模型路由到 llama.cpp，.litertlm 包路由到 LiteRT-LM，覆盖 Android、iOS、macOS、Linux、Windows 与 Web（实验性）。提供单一 API：流式与多轮会话、并行生成、JSON schema 约束输出、工具调用、多模态图像/音频输入、语音转写与合成、嵌入与重排、LoRA 适配器、图像生成（预览）。提示词保留在设备端，无需推理服务器与 API key；原生目标下载模型后无需网络。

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

- 统一 API 同时支持 llama.cpp（GGUF）与 LiteRT-LM（.litertlm）两种运行时
- 结构化输出、工具调用、多模态输入、语音转写/合成、嵌入与图像生成
- 通过构建钩子下载预编译原生运行时，无需 C++ 工具链
- LLF3/Iinkling 等 GGUF 模型在 macOS arm64 CPU 上有验证的支持矩阵

## 适用场景

- 在 Flutter 移动/桌面应用中嵌入离线聊天与文本生成
- 构建本地 RAG 应用（嵌入与重排向量检索）
- 在浏览器端通过 WebGPU 加载 GGUF 模型做推理
- 让决策模型输出类型化的判断结果而无需生成文本

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: **Run LLMs on the user's device from Flutter and Dart, with one API.**
> L16:  Your Flutter or Dart app calls one llamadart API. llamadart routes GGUF models to llama.cpp and .litertlm bundles 
> L11: `llamadart` runs GGUF models through llama.cpp and `.litertlm` bundles through

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-27", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-20"]
    y-axis "stars" 91 --> 98
    line [92, 93, 94, 95, 97, 97]
```

2026-11-21 92 → 2026-12-20 97（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b01453ffa890` · [字段定义](../../DATASET.md)*
