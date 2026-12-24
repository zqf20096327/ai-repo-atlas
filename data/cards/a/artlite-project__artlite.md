# artlite-project/artlite

⭐ 39 · Python · LGPL-2.1 · 推送 2026-12-23 · [GitHub](https://github.com/artlite-project/artlite) · [官网](https://artlite-project.github.io) · 个人维护

**面向 AMD Ryzen AI XDNA 2 NPU 的本地推理引擎与 API 服务器**

在 AMD Strix Point、Krackan Point 与 Strix Halo 处理器的 XDNA 2 NPU 上运行文本、视觉、语音模型与图像生成器，并通过兼容 OpenAI/Anthropic 的 API 服务器提供给应用与编码代理。自带 JIT 工具链，按模型形状与权重格式在运行时生成并编译 NPU 内核；支持 GGUF 文件、Hugging Face 与 ParoQuant 检查点加载。需要带 XDNA 2 NPU 的 Ryzen AI 处理器、Linux amdxdna 驱动（或 Windows 11）、libdrm、CMake、C++23 编译器与 uv。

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

- 兼容 OpenAI 与 Anthropic 的 API 服务器，含工具调用、结构化输出、提示缓存与并发请求
- 自有 JIT 工具链在运行时为每个模型的形状与权重格式生成 NPU 内核
- 加载 GGUF、Hugging Face 与 ParoQuant 检查点，模型覆盖文本、视觉、语音与图像生成
- 提供 CLI、API 服务器与基准测试工具（artlite-bench/artlite-probe）

## 适用场景

- 在 Ryzen AI 处理器的 NPU 上本地运行 LLM 与多模态模型
- 为 Claude Code、Codex 等编码代理提供本地 API 后端
- 在命令行做文本对话、图像视频问答、转录与语音合成

## 场景标签

`图像生成` `语音合成` `语音识别` `多模态` · 领域:内容生成

## 证据(README 行号)

> L10: Artlite runs language, vision and speech models and image generators on the XDNA 2 NPU of AMD Strix Point, Krackan
> L15: - **A local server for apps and agents.** OpenAI- and Anthropic-compatible APIs with tool calls, structured output,
> L24: You need a Ryzen AI processor with an XDNA 2 NPU, Linux with the `amdxdna` driver, libdrm, CMake, a C++23 compiler 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b4adab70fa23` · [字段定义](../../DATASET.md)*
