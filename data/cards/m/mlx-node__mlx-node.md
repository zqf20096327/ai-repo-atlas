# mlx-node/mlx-node

⭐ 176 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/mlx-node/mlx-node) · [官网](https://portato.si) · 组织维护

**在 Node.js 中运行 MLX 本地模型的引擎、CLI 与 TypeScript 库**

mlx-node 提供从 Node.js 运行 MLX 模型的原生引擎与十个 TypeScript 包，包含 CLI（mlx 命令）、兼容 OpenAI Responses 与 Anthropic Messages API 的 HTTP 服务器，以及聊天/工具调用、OCR、语音识别、语音合成、重排序、PII 遮蔽、GRPO/SFT 训练等库；另提供 Portato 桌面应用，集成聊天、编码 agent、浏览器操作与远程配对。面向希望在 Apple Silicon 设备本地运行模型的 Node.js 开发者。原生层为 Rust/C++，运行时不依赖 Python。当前版本 0.0.x，API 可能在版本间变动。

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

- CLI 与 HTTP 服务器，支持 OpenAI Responses API 与 Anthropic Messages API
- 覆盖聊天、OCR、ASR/TTS、重排序、PII 遮蔽、GRPO/SFT 训练的十个 npm 包
- 直接加载 GGUF 文件，超大模型专家权重从 SSD 读取
- Portato 桌面应用捆绑引擎与编码 agent，无需 Node.js

## 适用场景

- 在 Mac 上通过 HTTP 服务器向应用提供本地模型推理
- 在 Node.js 项目中集成聊天、工具调用与多模态能力
- 本地运行编码 agent 并接入 Claude Code
- 在 Apple Silicon 上做 GRPO/SFT 训练实验

## 场景标签

`推理引擎` `编码 Agent` `语音识别` `语音合成` · 领域:编码与开发

## 证据(README 行号)

> L13:  Run MLX models from Node.js: a CLI, an HTTP server and TypeScript packages on one native engine.
> L15: The public APIs are TypeScript. The native layer is Rust and C++ on top of MLX, and nothing needs Python at runtime

## 星数曲线

```mermaid
xychart-beta
    title "mlx-node/mlx-node 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 167 --> 177
    line [168, 170, 171, 173, 174, 175, 176, 176]
```

2026-11-18 168 → 2026-12-17 176（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `893303367878` · [字段定义](../../DATASET.md)*
