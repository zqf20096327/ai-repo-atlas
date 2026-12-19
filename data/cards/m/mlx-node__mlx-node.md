# mlx-node/mlx-node

⭐ 177 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/mlx-node/mlx-node) · [官网](https://portato.si) · 组织维护

**在 Node.js 中运行 MLX 本地模型的推理引擎与工具库**

mlx-node 提供从 Node.js 运行 MLX 模型的原生引擎：一个 `mlx` CLI、HTTP 服务器与十个 TypeScript 包（聊天/工具调用、OCR、语音识别、TTS、重排、PII 脱敏、GRPO/SFT 训练等），原生层为 Rust/C++，运行时无需 Python。主目标为 Apple Silicon + Metal；NVIDIA CUDA（Linux arm64/Windows ARM64）为仅推理预览。版本 0.0.x，API 可能在版本间变动。仓库同时发布桌面应用 Portato，捆绑引擎、CLI 与编码代理。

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

- CLI、HTTP 服务器与 10 个 TypeScript 包共用一个原生引擎，运行时无需 Python
- 服务器实现 OpenAI Responses API 与 Anthropic Messages API 两种接口
- 支持聊天、OCR、ASR、TTS、重排、PII 脱敏及 GRPO/SFT 训练
- 超过内存的大模型可将专家权重从 SSD 读取，并支持推测解码

## 适用场景

- 在 Mac 上用 Node.js 或 HTTP 接口跑本地 Qwen/Gemma 等模型
- 让编码代理在本地模型上执行读写文件与 shell 命令
- 本地处理文档 OCR、语音转写与文本转语音
- 在 Apple Silicon 上对 Qwen 系列做 GRPO/SFT 训练

## 场景标签

`推理引擎` `语音合成` `语音识别` `OCR` · 领域:内容生成

## 证据(README 行号)

> L13:  Run MLX models from Node.js: a CLI, an HTTP server and TypeScript packages on one native engine.
> L15: The public APIs are TypeScript. The native layer is Rust and C++ on top of MLX, and nothing needs Python at runtime

## 星数曲线

```mermaid
xychart-beta
    title "mlx-node/mlx-node 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-19"]
    y-axis "stars" 167 --> 178
    line [168, 170, 171, 173, 174, 175, 176, 177]
```

2026-11-20 168 → 2026-12-19 177（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `649365ffb890` · [字段定义](../../DATASET.md)*
