# artlite-project/artlite

⭐ 49 · Python · LGPL-2.1 · 推送 2026-12-30 · [GitHub](https://github.com/artlite-project/artlite) · [官网](https://artlite-project.github.io) · 组织维护

**在 AMD Ryzen AI NPU 上运行 LLM/视觉/语音模型并提供 API 服务的推理引擎**

面向搭载 XDNA 2 NPU 的 AMD Ryzen AI 处理器（Strix Point/Krackan Point/Strix Halo）的推理引擎，运行文本、视觉、语音模型与图像生成器，并通过 OpenAI 与 Anthropic 兼容 API 提供给应用和编码代理。内置 JIT 工具链在运行时按模型形状编译 NPU kernel，加载 GGUF 与 Hugging Face/ParoQuant 检查点。需要 amdxdna 驱动、libdrm、CMake、C++23 编译器与 uv，支持 Linux 与 Windows 11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | LGPL-2.1 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 兼容 API，支持工具调用、结构化输出、prompt 缓存与并发请求
- 自研 JIT 工具链按模型形状与权重格式生成并编译 NPU kernel
- 加载 GGUF、Hugging Face 与 ParoQuant 检查点
- 覆盖文本、图文视频问答、带说话人分离的转录、语音对话与图像生成

## 适用场景

- 在 Ryzen AI 笔记本本地运行 LLM 而不依赖云端 API
- 为 Claude Code/Codex 等编码代理提供本地推理后端
- 在 NPU 上跑图像生成与语音转录

## 场景标签

`推理引擎` `语音识别` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L10: Artlite runs language, vision and speech models and image generators on the XDNA 2 NPU of AMD Strix Point, Krackan
> L15: - **A local server for apps and agents.** OpenAI- and Anthropic-compatible APIs with tool calls, structured output,
> L19: - **Built for XDNA 2.** Artlite's own JIT toolchain generates every NPU kernel for the model's shapes and weight

## 星数曲线

```mermaid
xychart-beta
    title "artlite-project/artlite 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 29 --> 50
    line [30, 31, 32, 33, 34, 35, 37, 38, 39, 40, 41, 43, 47, 49]
```

2026-12-02 30 → 2027-01-01 49（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5b57747ef471` · [字段定义](../../DATASET.md)*
