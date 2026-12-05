# leehack/llamadart

⭐ 94 · Dart · MIT · 推送 2026-12-04 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**Dart/Flutter 跨端本地 LLM 推理包，统一封装 llama.cpp 与 LiteRT-LM**

一个 Dart package，通过统一 API 在 Android、iOS、macOS、Linux、Windows 与 Web（实验性）上运行本地 GGUF 模型（llama.cpp 后端）与 .litertlm 包（LiteRT-LM 后端）。功能覆盖流式对话与文本生成、结构化 JSON 输出、工具调用、嵌入、重排、多模态输入、语音识别与合成、文生图（预览）、LoRA 适配器与逐请求 token 统计。构建钩子自动解析原生运行时归档，消费者无需本地 C++ 工具链；模型载入设备后原生推理无需网络。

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

- 统一 Dart API 路由 GGUF（llama.cpp）与 .litertlm（LiteRT-LM）两类模型格式
- 支持流式生成、结构化 JSON、工具调用、嵌入、重排与多模态输入
- 语音识别（含原生实时 PCM 流式）、语音合成与文本生图（预览）
- 运行时 LoRA、per-request token 用量与能力检查；Android 支持 NPU/Hexagon HTP

## 适用场景

- 在 Flutter 应用中离线运行本地 LLM 对话与文本生成
- 移动端集成语音识别、语音合成等多模态能力
- 在浏览器中通过 WebGPU 桥运行 GGUF 模型

## 场景标签

`推理引擎` `语音识别` `语音合成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L7: `llamadart` is a Dart package for on-device inference. It runs GGUF models
> L54: Choose direct llamadart, Genkit, or Flutter Edge AI
> L164: `LlamaBackend()` routes by model file type. After a model loads,

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-27", "2026-12-05"]
    y-axis "stars" 77 --> 95
    line [81, 78, 88, 91, 92, 93, 94]
```

2026-11-02 81 → 2026-12-05 94（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cb26163e5ed6` · [字段定义](../../DATASET.md)*
