# mlx-node/mlx-node

⭐ 178 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mlx-node/mlx-node) · [官网](https://portato.si) · 组织维护

**在 Apple Silicon 上用 Node.js 运行本地 MLX 模型的引擎**

mlx-node 提供在 Node.js 中运行 MLX 模型的能力，包含 CLI、HTTP 服务器与十个 TypeScript 包，原生层为 Rust/C++，运行时不需要 Python。主要面向 Apple Silicon + Metal，NVIDIA CUDA（Linux/Windows ARM64）为推理预览。服务器兼容 OpenAI Responses API 与 Anthropic Messages API；覆盖聊天、OCR、语音识别、语音合成、重排、PII 脱敏与 GRPO/SFT 训练。版本 0.0.x，API 可能在版本间变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- CLI、HTTP 服务器与十个 @mlx-node TypeScript 包共用一个原生引擎
- 服务器兼容 OpenAI Responses API 与 Anthropic Messages API
- 支持 OCR（PaddleOCR-VL）、ASR/TTS（Qwen3-ASR/TTS）、重排与 GRPO/SFT 训练
- Portato 桌面应用捆绑引擎，含聊天、编码 agent、浏览器操作与 iPhone 配套端

## 适用场景

- 在 Mac 本地运行聊天模型并提供 API 服务
- 在 Node.js 应用中集成本地模型的对话、工具调用与嵌入
- 在 Apple Silicon 上做 GRPO/SFT 微调训练
- 本地处理 OCR、语音转写、语音合成与 PII 脱敏

## 场景标签

`推理引擎` `语音识别` `语音合成` `OCR` · 领域:内容生成

## 证据(README 行号)

> L13:  Run MLX models from Node.js: a CLI, an HTTP server and TypeScript packages on one native engine.
> L15: The public APIs are TypeScript. The native layer is Rust and C++ on top of MLX, and nothing needs Python at runtime
> L6:  built on mlx-node, the open source engine and libraries in this repository.

## 星数曲线

```mermaid
xychart-beta
    title "mlx-node/mlx-node 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 167 --> 179
    line [168, 170, 171, 173, 174, 175, 176, 177, 178, 178]
```

2026-11-25 168 → 2026-12-24 178（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ad87d59963cb` · [字段定义](../../DATASET.md)*
