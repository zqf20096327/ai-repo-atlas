# erfanzar/inferrax

⭐ 1,100 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/erfanzar/inferrax) · 个人维护

**面向 Apple Silicon 的 Rust+Metal LLM 推理与 API 服务器**

以 Rust 编写、基于 Metal 4.1 的 Apple Silicon 本地推理引擎，同时暴露 OpenAI 与 Anthropic 兼容的 HTTP/SSE 服务端点。直接读取 MLX SafeTensors、.rax 打包格式与 Hugging Face 仓库，无需 Python 或 MLX 运行时。针对 MoE 模型采用按需专家加载与有界 SLRU 显存池，使 95B-A7B 检查点在约 23 GiB 统一内存中运行且无 macOS swap；支持推测解码、视觉输入与 Ollama 风格的 agent CLI 启动器。仅限 macOS，仅推理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI + Anthropic 兼容 HTTP/SSE 服务器（/v1/chat/completions、/v1/messages 等端点）
- 有界 SLRU GPU 专家缓存，95B-A7B MoE 峰值内存约 23 GiB、0 swap
- 支持 .rax 打包格式与 Hugging Face Hub 读写（纯 Rust TLS 客户端）
- Ollama 风格 agent 启动器，支持 claude/codex/opencode 等 CLI

## 适用场景

- 在 32-36 GiB 内存的 Mac 上本地运行大参数 MoE 模型
- 为 Claude Code 等本地 agent CLI 提供自托管 API 后端
- 对 MLX 检查点做量化打包并发布到 Hugging Face Hub
- 本地部署带图像输入的多模态推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Native Rust and Metal inference engine and OpenAI/Anthropic server for Apple Silicon. Reads MLX SafeTensors, pre-pac
> L12: > Apple Silicon macOS only, inference-only. Developed and benchmarked on Apple M5 Max/Pro (Metal 4.1 NAX `tensor_op
> L62: `inferrax serve` includes an OpenAI + Anthropic HTTP/SSE server (`/v1/chat/completions`, `/v1/responses`, `/v1/comp

## 星数曲线

```mermaid
xychart-beta
    title "erfanzar/inferrax 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 189 --> 1182
    line [271, 645, 789, 839, 938, 1100]
```

2026-12-24 271 → 2026-12-30 1,100（+829）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6896c6f45db0` · [字段定义](../../DATASET.md)*
