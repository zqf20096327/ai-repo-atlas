# tinjakr/mometal

⭐ 42 · Objective-C++ · MIT · 推送 2026-12-16 · [GitHub](https://github.com/tinjakr/mometal) · 个人维护

**面向 Apple Silicon 的零依赖本地 LLM 推理引擎**

用 C++20/Objective-C++/Metal 编写的本地推理引擎，面向 Apple Silicon：GPU 运行离线编译的 Metal 着色器，CoreML 将部分 MLP 通道卸载到神经网络引擎做 prompt prefill，权重在 ANE 与 GPU 间共享；支持推测解码、Radix KV 前缀缓存、20 种量化格式，读取 GGUF 与 safetensors 权重。内置 HuggingFace 下载器与 OpenAI/Anthropic 兼容 HTTP 服务器，附菜单栏助手应用 Lasta。限制：仅支持 macOS 15+ on Apple Silicon，需 Xcode Metal 离线工具链与 CMake 从源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ANE 与 GPU 共享同一份权重做异构 prefill（CoreML, SIP-safe）
- 推测解码：DFlash 2 + Wide-DAG + M=8 Adaptive BTV Tree
- 零运行时依赖：不依赖 Python/MLX/外部 JSON 与 HTTP 库
- OpenAI 与 Anthropic 兼容的 HTTP 服务器及多模型 router

## 适用场景

- 在 Mac 上本地运行 Qwen/Llama 等开源模型并兼容 OpenAI API 的客户端
- 利用神经网络引擎加速 prompt 处理
- 通过菜单栏应用做本地视觉、语音与字幕翻译

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L8: A zero-dependency C++20, Objective-C++, Metal, and Apple Neural Engine (ANE) inference engine for Apple Silicon.
> L10: `mometal` pairs a universal multi-quant block execution engine (`BlockGraphModel`) with offline-compiled Metal GPU 
> L21: - **OpenAI & Anthropic HTTP server:** `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/models`, `/v

## 星数曲线

```mermaid
xychart-beta
    title "tinjakr/mometal 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 28 --> 43
    line [29, 30, 34, 36, 37, 39, 40, 41, 42, 42]
```

2026-12-03 29 → 2026-12-24 42（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8f5595565d31` · [字段定义](../../DATASET.md)*
