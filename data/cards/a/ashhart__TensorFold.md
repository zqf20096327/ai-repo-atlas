# ashhart/TensorFold

⭐ 2,756 · Zig · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/ashhart/TensorFold) · [官网](https://tensorfold.dev) · 个人维护

**开发者在 Metal/CUDA/HIP GPU 上本地运行 LLM 的推理引擎**

以单个 Zig 二进制提供 LLM 推理服务：读取模型 checkpoint、对请求分词，直接运行 Metal、CUDA 或 HIP 内核，无需 Python 或 MLX 安装。覆盖 Apple Silicon、NVIDIA、AMD GPU 平台，提供 chat/completions、Responses、Anthropic Messages API，内置 chat 命令与 MCP 工具接入 AI 编码助手。AMD 与 Windows NVIDIA 路径需从源码用 Zig 构建；模型权重许可证独立。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Zig 二进制推理，Metal/CUDA/HIP 内核直连，无需 Python
- 提供 chat/completions、Responses、Anthropic Messages 兼容 API
- MCP 工具供 Claude Code/Codex/Cursor 管理本地模型与服务
- 实验性 Living Weights：在运行中的模型权重内注入新知识

## 适用场景

- 在 Apple Silicon Mac 上本地部署并服务开源模型
- 为本地开发工作流提供 OpenAI/Anthropic 兼容推理端点
- 通过 MCP 让 AI 编码助手管理本机模型与服务器

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: TensorFold serves language models from a Zig binary on Apple Silicon, NVIDIA and AMD GPUs.
> L9: The engine reads checkpoints, tokenizes requests and runs Metal, CUDA or HIP kernels directly.
> L72: The API also serves completions, Responses and Anthropic Messages. `/v1/models` lists the served name.

## 星数曲线

```mermaid
xychart-beta
    title "ashhart/TensorFold 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2236 --> 2803
    line [2283, 2314, 2326, 2344, 2356, 2368, 2376, 2388, 2431, 2480, 2507, 2522, 2533, 2553, 2578, 2595, 2606, 2620, 2637, 2646, 2686, 2705, 2721, 2733, 2748, 2756]
```

2026-11-17 2,283 → 2026-12-16 2,756（+473）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `5b1eb6e2b9ab` · [字段定义](../../DATASET.md)*
