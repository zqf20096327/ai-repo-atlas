# ashhart/TensorFold

⭐ 2,925 · Zig · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ashhart/TensorFold) · [官网](https://tensorfold.dev) · 个人维护

**本地运行 LLM 的推理服务器：给开发者提供 Metal/CUDA/HIP 服务**

以 Zig 单一二进制提供本地语言模型服务，覆盖 Apple Silicon、NVIDIA 与 AMD GPU，直接读取 checkpoint 并运行 Metal、CUDA 或 HIP 内核，无需 Python 或 MLX 安装。提供 OpenAI 与 Anthropic 兼容 API、终端聊天和 MCP 工具，并通过 tensorfold setup 一键配置 Claude Code、Codex、Cursor 等五个编码代理接入本地端点。模型权重遵循各自许可；Linux NVIDIA 需 glibc 2.28+ 与 R580+ 驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Zig 单二进制本地推理服务，无需 Python 或 MLX
- 提供 OpenAI 与 Anthropic 兼容 API（/v1/chat/completions 等）
- tensorfold setup 一键接入五个编码代理并配置 MCP
- 安装包带 Ed25519 签名与 SHA-256 校验

## 适用场景

- 在 Apple Silicon 或 NVIDIA/AMD GPU 上本地运行语言模型
- 给 Claude Code、Cursor 等编码代理接入本地模型端点
- 通过 MCP 让编码代理管理本地模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: TensorFold serves language models from a Zig binary on Apple Silicon, NVIDIA and AMD GPUs.
> L9: The engine reads checkpoints, tokenizes requests and runs Metal, CUDA or HIP kernels directly.
> L79: - **OpenAI & Anthropic API:** serves `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/messages`, an

## 星数曲线

```mermaid
xychart-beta
    title "ashhart/TensorFold 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2562 --> 2958
    line [2595, 2606, 2620, 2637, 2646, 2686, 2705, 2721, 2733, 2748, 2756, 2764, 2777, 2782, 2794, 2816, 2828, 2836, 2848, 2857, 2870, 2877, 2885, 2908, 2917, 2925, 2925]
```

2026-12-04 2,595 → 2027-01-02 2,925（+330）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `31b4043a8a37` · [字段定义](../../DATASET.md)*
