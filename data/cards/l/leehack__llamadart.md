# leehack/llamadart

⭐ 93 · Dart · MIT · 推送 2026-11-28 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**给 Dart/Flutter 开发者的设备端 LLM 推理 Dart 包**

一个 Dart 包，通过统一 API 在 Android、iOS、macOS、Linux、Windows 与 Web（实验性）上运行本地模型：GGUF 走 llama.cpp，.litertlm 走 LiteRT-LM。功能覆盖流式聊天与文本生成、JSON 结构化输出、工具调用、嵌入与重排序、多模态输入、语音识别/合成、文生图（Preview）以及 LoRA 适配器。消费者无需本地 C++ 工具链，构建钩子自动解析原生运行时归档；Web 需运行一次 setup 脚本并依赖 WebGPU 桥。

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

- 统一 Dart API 封装 llama.cpp 与 LiteRT-LM 双运行时
- 支持流式生成、工具调用、嵌入、重排序与多模态输入
- 原生平台支持语音识别/合成与文生图（Preview）
- Web 端通过 WebGPU 桥与单线程核心自动回退策略运行

## 适用场景

- 在 Flutter 应用中离线运行 GGUF 模型做聊天与文本生成
- 移动端部署 LiteRT-LM 的 Gemma/Qwen 模型并使用 GPU/NPU
- 浏览器内加载 GGUF 模型实现设备端推理
- 为本地模型添加语音输入输出与图像理解能力

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: `llamadart` is a Dart package for on-device inference. It runs GGUF models
> L49: All five engine types implement `LlamadartEngine<C extends EngineCapabilities>`

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-27", "2026-11-29"]
    y-axis "stars" 77 --> 94
    line [78, 79, 81, 78, 88, 91, 92, 93, 93]
```

2026-10-27 78 → 2026-11-29 93（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d29cec4e2792` · [字段定义](../../DATASET.md)*
