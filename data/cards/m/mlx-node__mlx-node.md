# mlx-node/mlx-node

⭐ 180 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mlx-node/mlx-node) · [官网](https://portato.si) · 组织维护

**在 Node.js 中运行 MLX 本地模型的推理引擎与工具库**

mlx-node 提供从 Node.js 运行 MLX 模型的原生引擎：含 CLI（mlx 命令）、HTTP 服务器（兼容 OpenAI Responses API 与 Anthropic Messages API）及十个 TypeScript 包，覆盖聊天、工具调用、OCR、语音识别、语音合成、重排序、PII 脱敏与 GRPO/SFT 训练，运行时无需 Python。主目标为 Apple Silicon + Metal；CUDA 仅推理预览。v0.0.x 阶段，API 可能随版本变动。另提供内置该引擎的桌面应用 Portato 与 iPhone 版。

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

- CLI、HTTP 服务器与十个 TypeScript 包共享一个原生引擎，运行时无需 Python
- 覆盖聊天/图像/OCR/ASR/TTS/重排序/PII 脱敏及 GRPO、SFT 训练
- 服务器提供 OpenAI Responses API 与 Anthropic Messages API 端点
- 支持从 SSD 读取专家权重运行超出内存的模型，并有磁盘缓存

## 适用场景

- 在 Mac 上通过本地模型聊天和处理文档、PDF
- 在 Node.js 应用中集成本地模型的文本、语音与 OCR 能力
- 在 Apple Silicon 上做 GRPO/SFT 模型微调
- 用本地模型运行 Claude Code 或编码 agent

## 场景标签

`推理引擎` `微调` `强化学习` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13:  Run MLX models from Node.js: a CLI, an HTTP server and TypeScript packages on one native engine.
> L15: The public APIs are TypeScript. The native layer is Rust and C++ on top of MLX, and nothing needs Python at runtime
> L80: `mlx serve` starts the same server. It speaks the OpenAI Responses API (`POST /v1/responses`) and the Anthropic Mes

## 星数曲线

```mermaid
xychart-beta
    title "mlx-node/mlx-node 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-21", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 172 --> 181
    line [173, 174, 175, 176, 177, 178, 179, 180, 180]
```

2026-12-03 173 → 2027-01-01 180（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `58c26a710294` · [字段定义](../../DATASET.md)*
