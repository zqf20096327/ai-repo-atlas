# artlite-project/artlite

⭐ 49 · Python · LGPL-2.1 · 推送 2026-12-30 · [GitHub](https://github.com/artlite-project/artlite) · [官网](https://artlite-project.github.io) · 组织维护

**在 AMD Ryzen AI XDNA 2 NPU 上运行 LLM、视觉、语音与图像生成的推理引擎**

面向 AMD Strix Point、Krackan Point 与 Strix Halo 处理器的 XDNA 2 NPU 的推理引擎，支持文本、图像、视频、语音（含带说话人分轨的转录、语音对话）与图像生成模型，加载 GGUF、Hugging Face 及 ParoQuant 格式文件。内置 JIT 工具链按模型形状生成并编译 NPU kernel，运行时通过 amdxdna 驱动提交事务。提供 OpenAI 与 Anthropic 兼容 API 的本地服务器及 CLI、基准工具。要求 XDNA 2 NPU 硬件与 amdxdna 驱动、libdrm、CMake、C++23 编译器与 uv。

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

- OpenAI 与 Anthropic 兼容 API 服务器，支持工具调用、结构化输出、提示缓存与并发请求
- 自研 JIT 工具链按模型形状与权重格式生成 NPU kernel 并运行时编译
- 加载 GGUF、Hugging Face checkpoint 与 ParoQuant checkpoint
- 覆盖文本、图像/视频问答、语音转录、TTS、embeddings 与图像生成

## 适用场景

- 在 Ryzen AI 笔记本本地运行 LLM 供应用与编码 agent 调用
- 本地跑图像与视频问答、语音转录和图像生成
- 为 NPU 推理性能做基准测试与调优

## 场景标签

`推理引擎` `图像生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L11: Point and Strix Halo processors, and serves them to apps and coding agents.
> L15: - **A local server for apps and agents.** OpenAI- and Anthropic-compatible APIs with tool calls, structured output,
> L19: - **Built for XDNA 2.** Artlite's own JIT toolchain generates every NPU kernel for the model's shapes and weight

## 星数曲线

```mermaid
xychart-beta
    title "artlite-project/artlite 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 30 --> 50
    line [31, 32, 33, 34, 35, 37, 38, 39, 40, 41, 43, 47, 49, 49]
```

2026-12-03 31 → 2027-01-02 49（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3472b12f65d4` · [字段定义](../../DATASET.md)*
