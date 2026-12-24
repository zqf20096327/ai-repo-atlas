# mlx-node/mlx-node

⭐ 178 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mlx-node/mlx-node) · [官网](https://portato.si) · 组织维护

**从 Node.js 运行本地 MLX 模型的引擎：CLI、HTTP 服务器与 TypeScript 包**

mlx-node 是在 Node.js 中运行 MLX 模型的原生引擎与库集合：提供 `mlx` CLI（下载/转换/服务/训练）、HTTP 服务器（OpenAI Responses 与 Anthropic Messages API）及 10 个 @mlx-node 包，覆盖对话、OCR、语音识别、语音合成、重排序、PII 掩码与 GRPO/SFT 训练。原生层为 Rust/C++，运行时无需 Python。主要面向 Apple Silicon + Metal；Linux/Windows ARM64 的 CUDA 推理为预览。版本 0.0.x，API 可能在版本间变化。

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

- CLI + HTTP 服务器 + 10 个 TypeScript 包共用一个原生引擎，运行时无需 Python
- 服务器提供 OpenAI Responses 与 Anthropic Messages 两种 API 及重排序、音频路由
- 支持 GGUF 直接加载、推测解码与多会话并发批处理、重启后磁盘缓存恢复
- 附 GRPO/SFT 训练包 @mlx-node/trl（Apple Silicon）

## 适用场景

- 在 Mac 上本地跑模型做聊天、OCR、语音与重排序
- 本地 HTTP 服务器给应用提供 OpenAI/Anthropic 兼容接口
- 在 Apple Silicon 上对 Qwen3 系列做 GRPO/SFT 训练
- 用 Portato 桌面端进行本地模型的聊天与编码代理工作

## 场景标签

`语音合成` `语音识别` `OCR` `强化学习` · 领域:内容生成

## 证据(README 行号)

> L13:  Run MLX models from Node.js: a CLI, an HTTP server and TypeScript packages on one native engine.
> L15: The public APIs are TypeScript. The native layer is Rust and C++ on top of MLX, and nothing needs Python at runtime
> L80: `mlx serve` starts the same server. It speaks the OpenAI Responses API (`POST /v1/responses`) and the Anthropic Mes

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8e9b3c043324` · [字段定义](../../DATASET.md)*
