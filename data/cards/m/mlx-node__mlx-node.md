# mlx-node/mlx-node

⭐ 173 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/mlx-node/mlx-node) · [官网](https://portato.si) · 组织维护

**让 Node.js 在 Mac 上本地运行 MLX 模型的引擎与库**

mlx-node 是从 Node.js 运行 MLX 模型的原生引擎与 TypeScript 库集合，提供 CLI、HTTP 服务器和十个 @mlx-node 包，覆盖聊天、图像、OCR、语音识别、语音合成、重排序、PII 脱敏与 GRPO/SFT 训练。原生层为 Rust 和 C++，运行时不需要 Python。主目标为 Apple Silicon + Metal；Linux arm64 与 Windows ARM64 的 NVIDIA CUDA 为仅推理预览版。当前版本 0.0.x，API 可能在版本间变更。仓库同页提供基于它的菜单栏应用 Portato。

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

- CLI 提供 download/serve/agent/convert/tts/rerank 等命令，HTTP 服务器支持 OpenAI Responses API 与 Anthropic Messages API
- 十个 npm 包覆盖聊天、多模态、OCR、ASR、TTS、重排序、PII 脱敏与 GRPO/SFT 训练
- 支持加载 GGUF 文件与超出内存的大模型（专家权重从 SSD 读取），部分模型支持推测解码
- 不依赖 Python；macOS 主路径提供预编译 npm 二进制与自更新的 Portato 桌面应用

## 适用场景

- 在 Mac 上通过 Node.js 或 HTTP 服务本地运行 Qwen、Gemma 等模型
- 本地跑 OCR、语音识别、语音合成与文档重排序任务
- 用 GRPO/SFT 在 Apple Silicon 上训练 Qwen3 系列
- 通过 Portato 在菜单栏进行本地聊天与文件夹内编码代理工作

## 场景标签

`语音合成` `语音识别` `OCR` `强化学习` · 领域:内容生成

## 证据(README 行号)

> L13:  Run MLX models from Node.js: a CLI, an HTTP server and TypeScript packages on one native engine.
> L15: The public APIs are TypeScript. The native layer is Rust and C++ on top of MLX, and nothing needs Python at runtime
> L77: `mlx serve` starts the same server. It speaks the OpenAI Responses API (`POST /v1/responses`) and the Anthropic Mes

## 星数曲线

```mermaid
xychart-beta
    title "mlx-node/mlx-node 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-07"]
    y-axis "stars" 165 --> 174
    line [166, 167, 168, 170, 171, 173, 173]
```

2026-11-07 166 → 2026-12-07 173（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a3fc7cf45f0b` · [字段定义](../../DATASET.md)*
