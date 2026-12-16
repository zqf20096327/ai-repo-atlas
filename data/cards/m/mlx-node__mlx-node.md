# mlx-node/mlx-node

⭐ 176 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/mlx-node/mlx-node) · [官网](https://portato.si) · 组织维护

**在 Mac 上从 Node.js 运行本地 MLX 模型的引擎与工具集**

mlx-node 是一个原生引擎与 TypeScript 包集合，用于在 Node.js 中运行 MLX 模型：提供 CLI、OpenAI/Anthropic 兼容的 HTTP 服务器，以及聊天/工具调用、OCR、语音识别、语音合成、重排序、PII 脱敏、GRPO/SFT 训练等十个公开包。原生层为 Rust/C++，运行时不依赖 Python。主要面向 Apple Silicon（Metal），Linux/Windows arm64 的 CUDA 为推理预览；版本 0.0.x，API 可能在版本间变化。配套 Portato 菜单栏桌面应用捆绑引擎与编码 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- CLI 提供 download/serve/agent/launch/convert/tts/rerank/redact 等命令
- HTTP 服务器支持 OpenAI Responses API 与 Anthropic Messages API，无 /v1/chat/completions
- 支持大于内存的模型（专家权重从 SSD 读取）与并发推理、磁盘缓存
- 包含 GRPO（四种 loss 类型）与 SFT 训练包 @mlx-node/trl

## 适用场景

- 在 Apple Silicon Mac 上本地运行 Qwen 等模型做聊天与文档问答
- 为本地编码 agent 提供模型目录与 HTTP 推理服务
- 本地做语音转文字、语音合成与文档 OCR
- 在 Mac 上对 Qwen 系列模型做 GRPO/SFT 训练

## 场景标签

`语音合成` `语音识别` `OCR` `文档问答` · 领域:内容生成

## 证据(README 行号)

> L13:  Run MLX models from Node.js: a CLI, an HTTP server and TypeScript packages on one native engine.
> L15: The public APIs are TypeScript. The native layer is Rust and C++ on top of MLX, and nothing needs Python at runtime
> L77: `mlx serve` starts the same server. It speaks the OpenAI Responses API (`POST /v1/responses`) and the Anthropic Mes

## 星数曲线

```mermaid
xychart-beta
    title "mlx-node/mlx-node 星数(近 8 点)"
    x-axis ["2026-11-17", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 167 --> 177
    line [168, 170, 171, 173, 174, 175, 176, 176]
```

2026-11-17 168 → 2026-12-16 176（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `dfc7bf283c21` · [字段定义](../../DATASET.md)*
