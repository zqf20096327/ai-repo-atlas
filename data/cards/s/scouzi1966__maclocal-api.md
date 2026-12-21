# scouzi1966/maclocal-api

⭐ 357 · Swift · MIT · 推送 2026-12-20 · [GitHub](https://github.com/scouzi1966/maclocal-api) · 个人维护

**把 Apple Silicon Mac 变成本地 OpenAI 兼容 AI 服务器的 CLI**

AFM（maclocal-api）以 Swift 编写，提供 `afm` 命令行与本地 HTTP 服务器，将 MLX 模型、Apple 端侧 Foundation Models、DwarfStar 检查点及 Ollama/LM Studio 等本地服务聚合到单一 OpenAI 兼容端点（127.0.0.1:9999/v1）。支持聊天、流式、工具调用、结构化输出、embeddings、OCR、语音转写、图像生成等端点，并内置 TUI 聊天与 WebUI。限定 Apple Silicon Mac 与 macOS 26+/Xcode 工具链，模型权重首次使用时从 Hugging Face 下载。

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

- 聚合 MLX/Apple Foundation Models/DwarfStar 为单一 OpenAI 兼容 API
- 本地推理，无需云端账户或 API key
- 工具调用多格式自动检测与 xgrammar 结构化输出约束
- Gateway 模式统一纳管 Ollama、LM Studio、Jan 等本地服务器

## 适用场景

- 在 Mac 上本地跑模型，接入现有 OpenAI 兼容客户端与 SDK
- 为多轮工具调用型 agent 提供本地推理后端
- 用 --eval 对本地 MLX 模型跑确定性评测套件
- 通过 TUI 在终端进行私密本地对话

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L36: AFM turns an Apple Silicon Mac into a private, OpenAI-compatible AI server. Run Hugging Face MLX models or Apple’s 
> L172: |**Gateway**|One model list for Ollama, LM Studio, Jan, and other local servers|`afm --gateway`|
> L240: |`POST`|`/v1/chat/completions`|Chat, SSE streaming, tools, reasoning, structured output, logprobs|

## 星数曲线

```mermaid
xychart-beta
    title "scouzi1966/maclocal-api 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-18", "2026-12-21"]
    y-axis "stars" 352 --> 358
    line [354, 353, 354, 355, 354, 355, 356, 357]
```

2026-11-22 354 → 2026-12-21 357（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `ebc8de5a2111` · [字段定义](../../DATASET.md)*
