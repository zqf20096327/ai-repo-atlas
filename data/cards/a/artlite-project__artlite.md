# artlite-project/artlite

⭐ 39 · Python · LGPL-2.1 · 推送 2026-12-22 · [GitHub](https://github.com/artlite-project/artlite) · [官网](https://artlite-project.github.io) · 组织维护

**AMD Ryzen AI NPU 的本地推理引擎，为应用与 agent 提供服务**

在 AMD Strix Point/Krackan Point/Strix Halo 处理器的 XDNA 2 NPU 上运行语言、视觉、语音模型与图像生成器，并向应用和编码 agent 提供服务。自带 JIT 工具链按模型形状与权重格式生成并编译 NPU 内核；提供 OpenAI 与 Anthropic 兼容 API 服务器，支持工具调用、结构化输出、提示缓存与并发请求。要求 Ryzen AI 处理器、Linux amdxdna 驱动、libdrm、CMake、C++23 编译器与 uv；加载 GGUF、Hugging Face 与 ParoQuant 格式文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | LGPL-2.1 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 兼容 API 服务器，支持工具调用、结构化输出与提示缓存
- 自有 JIT 工具链按模型形状与权重格式在运行时生成并编译 NPU 内核
- 支持文本、图像、视频理解、语音转录、TTS、语音对话、嵌入与图像生成
- 加载 GGUF 文件、Hugging Face checkpoints 与 ParoQuant checkpoints

## 适用场景

- 在 Ryzen AI 笔记本上本地运行 LLM 与多模态模型
- 为 Claude Code、Codex、opencode 等编码 agent 提供本地 API 后端
- 在 NPU 上生成图像与转录带说话人标记的语音

## 场景标签

`推理引擎` `图像生成` `语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L10: Artlite runs language, vision and speech models and image generators on the XDNA 2 NPU of AMD Strix Point, Krackan
> L15: - **A local server for apps and agents.** OpenAI- and Anthropic-compatible APIs with tool calls, structured output,
> L24: You need a Ryzen AI processor with an XDNA 2 NPU, Linux with the `amdxdna` driver, libdrm, CMake, a C++23 compiler 

## 星数曲线

```mermaid
xychart-beta
    title "artlite-project/artlite 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 24 --> 40
    line [25, 28, 29, 30, 31, 32, 33, 34, 35, 37, 38, 39, 39]
```

2026-11-24 25 → 2026-12-23 39（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `85762776ae94` · [字段定义](../../DATASET.md)*
