# artlite-project/artlite

⭐ 39 · Python · LGPL-2.1 · 推送 2026-12-23 · [GitHub](https://github.com/artlite-project/artlite) · [官网](https://artlite-project.github.io) · 组织维护

**在 AMD Ryzen AI NPU 上运行 LLM/视觉/语音/图像生成的本地推理引擎**

Artlite 是面向 AMD Ryzen AI 处理器 XDNA 2 NPU 的本地推理引擎，运行文本、视觉、语音模型与图像生成器（Llama、Qwen、Gemma、Stable Diffusion 等），并提供 OpenAI 与 Anthropic 兼容的 API 服务器供应用和编码 agent 接入，支持工具调用、结构化输出、提示缓存与并发请求。通过自带 JIT 工具链按模型形状与权重格式生成并运行时编译 NPU 内核；加载 GGUF、Hugging Face 与 ParoQuant 检查点格式。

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

- OpenAI/Anthropic 兼容 API 服务器，含工具调用、结构化输出、提示缓存与并发请求
- 自带 JIT 工具链按模型形状运行时编译 NPU 内核（MLIR-AIE/IRON 流程）
- 支持文本、图像/视频问答、带说话人转录、语音对话、embedding 与图像生成
- 加载 GGUF、Hugging Face 与 ParoQuant 三种权重格式

## 适用场景

- 在 Ryzen AI 笔记本上本地运行 LLM 与图像生成
- 为 Claude Code、Codex 等编码 agent 提供本地 API 后端
- 命令行做图像/视频问答与语音转录

## 场景标签

`推理引擎` `图像生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L10: Artlite runs language, vision and speech models and image generators on the XDNA 2 NPU of AMD Strix Point, Krackan
> L15: - **A local server for apps and agents.** OpenAI- and Anthropic-compatible APIs with tool calls, structured output,
> L19: - **Built for XDNA 2.** Artlite's own JIT toolchain generates every NPU kernel for the model's shapes and weight

## 星数曲线

```mermaid
xychart-beta
    title "artlite-project/artlite 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 24 --> 40
    line [25, 28, 29, 30, 31, 32, 33, 34, 35, 37, 38, 39, 39]
```

2026-11-25 25 → 2026-12-24 39（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e62d175c88bd` · [字段定义](../../DATASET.md)*
