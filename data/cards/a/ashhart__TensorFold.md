# ashhart/TensorFold

⭐ 2,836 · Zig · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/ashhart/TensorFold) · [官网](https://tensorfold.dev) · 个人维护

**给开发者的本地 LLM 推理引擎，跑在 Metal/CUDA/HIP GPU 上**

以 Zig 二进制形式提供本地 LLM 推理与持久化服务：读取检查点、对请求分词，直接运行 Metal、CUDA 或 HIP 内核，服务无需安装 Python 或 MLX。提供终端聊天、OpenAI/Anthropic 兼容 API 端点与 MCP 工具，并通过 `tensorfold setup` 一键配置 Claude Code、Codex、Cursor、OpenCode、Continue 五种编码 agent 接入本地端点。安装覆盖 macOS（Homebrew/归档校验）、Linux（glibc 2.28+、NVIDIA R580+ 驱动）及 Windows PowerShell 与 AMD ROCm/HIP 路径，另有 Mac 应用与实验性的 Living Weights 功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Zig 二进制直接运行 Metal/CUDA/HIP 内核，无需 Python 或 MLX 安装
- 提供 OpenAI/Anthropic 兼容 API（/v1/chat/completions、/v1/messages 等端点）
- tensorfold setup 一键接入五种编码 agent 并写入 MCP 配置
- tensorfold mcp 支持检查硬件、拉取模型、启停本地服务器

## 适用场景

- 为本地编码 agent 提供离线推理端点
- 在 Apple Silicon/NVIDIA/AMD GPU 上运行本地模型服务
- 通过 MCP 让 Claude Code 或 Cursor 管理本地模型与服务器

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: TensorFold serves language models from a Zig binary on Apple Silicon, NVIDIA and AMD GPUs.
> L9: The engine reads checkpoints, tokenizes requests and runs Metal, CUDA or HIP kernels directly.
> L77: - **OpenAI & Anthropic API:** serves `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/messages`, an

## 星数曲线

```mermaid
xychart-beta
    title "ashhart/TensorFold 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2330 --> 2882
    line [2376, 2388, 2431, 2480, 2507, 2522, 2533, 2553, 2578, 2595, 2606, 2620, 2637, 2646, 2686, 2705, 2721, 2733, 2748, 2756, 2764, 2777, 2782, 2794, 2816, 2828, 2836]
```

2026-11-24 2,376 → 2026-12-23 2,836（+460）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0cc88747d891` · [字段定义](../../DATASET.md)*
