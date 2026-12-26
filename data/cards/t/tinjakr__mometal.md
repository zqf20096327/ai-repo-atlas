# tinjakr/mometal

⭐ 42 · Objective-C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/tinjakr/mometal) · 个人维护

**Apple Silicon 上的零依赖本地 LLM 推理引擎（C++20/Metal/ANE）**

面向 Apple Silicon Mac 的本地推理引擎，用 C++20/Objective-C++/Metal 实现，运行时无 Python 与第三方库依赖；ANE 与 GPU 共享一份权重，支持 ANE-Split 异构执行、投机解码（DFlash 2 + BTV Tree）、分页 Radix KV 前缀缓存与内置 Metal 语音转文本。提供 OpenAI 与 Anthropic 兼容的 HTTP 服务器、多模型 router，以及进程内链接的 Swift 原生 macOS 助手应用 Lasta v3。要求 macOS 15+、Xcode Metal 工具链与 CMake 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ANE 与 GPU 共享单份权重，支持 ANE-Split 异构执行
- 通用投机解码：DFlash 2 + Wide-DAG + M=8 Adaptive BTV Tree
- 内置 Metal 语音转文本（CohereAsrV2），提供 /v1/audio/transcriptions 接口
- OpenAI 与 Anthropic 兼容 HTTP 服务器 + 多模型 router

## 适用场景

- 在 Mac 上无 Python 依赖地本地运行 Qwen/Llama/Gemma 等模型
- 为 OpenAI/Anthropic 格式的 API 客户端提供本地推理后端
- 本地执行语音转文本并对外提供转写 API
- 构建带屏幕流与语音输入的原生 macOS 助手应用

## 场景标签

`推理引擎` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L8: A zero-dependency C++20, Objective-C++, Metal, and Apple Neural Engine (ANE) inference engine for Apple Silicon.
> L10: `mometal` pairs a universal multi-quant block execution engine (`BlockGraphModel`) with offline-compiled Metal GPU 
> L23: - **OpenAI & Anthropic HTTP server:** `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/audio/transc

## 星数曲线

```mermaid
xychart-beta
    title "tinjakr/mometal 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-26"]
    y-axis "stars" 28 --> 43
    line [29, 30, 34, 36, 37, 39, 40, 41, 42, 42]
```

2026-12-03 29 → 2026-12-26 42（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2260880df4ae` · [字段定义](../../DATASET.md)*
