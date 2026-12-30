# scouzi1966/maclocal-api

⭐ 357 · Swift · MIT · 推送 2026-12-27 · [GitHub](https://github.com/scouzi1966/maclocal-api) · 个人维护

**把 Apple Silicon Mac 变成本地 OpenAI 兼容 AI 服务器的 CLI**

AFM 提供一个 Swift 编写的命令行工具与本地服务器，聚合 Apple Foundation Models、MLX 模型及 DwarfStar 运行时，暴露 OpenAI 兼容的 HTTP API（chat/completions、embeddings、vision OCR 等），供已有客户端与 SDK 直接接入。支持流式输出、工具调用、结构化输出、推理内容提取、前缀缓存与 Prometheus 指标，内置 WebUI 与终端聊天界面。仅面向运行 macOS 26+ 的 Apple Silicon Mac；通过 Homebrew 或 pip wheel 安装，MLX 权重首次使用时从 Hugging Face 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一本地 OpenAI 兼容端点聚合 Apple Foundation Models 与 MLX 模型
- 原生 Swift 可执行文件，服务端无需 Python 运行时
- 工具调用格式自动检测（JSON/Qwen XML/Gemma/GLM 等）与 xgrammar 结构化输出
- Gateway 模式统一 Ollama、LM Studio、Jan 等本地服务器的模型列表

## 适用场景

- 在 Mac 本地运行模型并接入已有的 OpenAI 兼容客户端
- 为多轮工具调用 Agent 提供本地推理后端
- 用终端 TUI 进行私密对话与推理过程查看
- 对本地 MLX 模型运行确定性评估套件

## 场景标签

`推理引擎` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L38: AFM turns an Apple Silicon Mac into a private, OpenAI-compatible AI server. Run Hugging Face MLX models or Apple’s 
> L42: - Chat, streaming, tools, structured output, reasoning, and logprobs

## 星数曲线

```mermaid
xychart-beta
    title "scouzi1966/maclocal-api 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-18", "2026-12-21", "2026-12-30"]
    y-axis "stars" 353 --> 358
    line [354, 355, 354, 355, 356, 357, 357]
```

2026-12-01 354 → 2026-12-30 357（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c121320716ae` · [字段定义](../../DATASET.md)*
