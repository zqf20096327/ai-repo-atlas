# artlite-project/artlite

⭐ 38 · Python · LGPL-2.1 · 推送 2026-12-16 · [GitHub](https://github.com/artlite-project/artlite) · 个人维护

**AMD Ryzen AI NPU 上的本地推理引擎，为应用与编码代理提供 OpenAI/Anthropic 兼容服务**

面向 AMD Strix Point、Krackan Point 和 Strix Halo 处理器的 XDNA 2 NPU 的推理引擎，运行语言、视觉、语音模型与图像生成器，并通过 OpenAI/Anthropic 兼容 API 服务给应用与编码代理。内置 JIT 工具链，按模型的张量形状与权重格式生成 NPU kernel 并在运行时编译。支持文本、图像/视频问答、带说话人分离的转录、语音对话、嵌入与图像生成。要求 XDNA 2 NPU、Linux amdxdna 驱动、libdrm、CMake、C++23 编译器与 uv，亦支持 Windows 11 与 NixOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | LGPL-2.1 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Anthropic 兼容 API 服务，支持工具调用、结构化输出、prompt 缓存与并发请求
- 自研 JIT 工具链按模型形状与权重格式运行时编译 NPU kernel
- 支持文本、视觉、语音（含说话人分离转录）与图像生成模型
- 加载 GGUF 文件、Hugging Face checkpoint 与 ParoQuant checkpoint

## 适用场景

- 在 Ryzen AI 笔记本的 NPU 上本地运行 LLM、视觉与语音模型
- 把本地 NPU 作为 Claude Code、Codex 等编码代理的后端
- 本地批量转录带说话人标签的音频
- 在无网络环境下生成图像与嵌入

## 场景标签

`推理引擎` `语音识别` `图像生成` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L11: Point and Strix Halo processors, and serves them to apps and coding agents.
> L15: - **A local server for apps and agents.** OpenAI- and Anthropic-compatible APIs with tool calls, structured output,
> L19: - **Built for XDNA 2.** Artlite's own JIT toolchain generates every NPU kernel for the model's shapes and weight

## 星数曲线

```mermaid
xychart-beta
    title "artlite-project/artlite 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 11 --> 39
    line [13, 15, 16, 22, 24, 25, 28, 29, 30, 31, 32, 33, 34, 35, 37, 37]
```

2026-11-18 13 → 2026-12-17 37（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3e16c9924b1e` · [字段定义](../../DATASET.md)*
