# ashhart/TensorFold

⭐ 2,877 · Zig · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/ashhart/TensorFold) · [官网](https://tensorfold.dev) · 个人维护

**Zig 单二进制本地 LLM 推理服务，供编码 agent 接入**

用 Zig 编写的单二进制推理引擎，在 Apple Silicon、NVIDIA 与 AMD GPU 上通过 Metal、CUDA 或 HIP 内核直接运行语言模型 checkpoint，服务不依赖 Python 或 MLX。提供本地 OpenAI 与 Anthropic 兼容 API、终端聊天、MCP 工具，并可通过 tensorfold setup 命令将本地端点写入 Claude Code、Codex、Cursor、OpenCode、Continue 等编码 agent 配置。macOS 支持 Homebrew 安装，Linux/Windows 提供发布包归档，另有源码构建选项。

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

- 单 Zig 二进制提供 Metal/CUDA/HIP 三种 GPU 后端，无需 Python 或 MLX
- 提供 OpenAI 与 Anthropic 兼容 API（/v1/chat/completions、/v1/messages 等）
- tensorfold setup 一条命令向 5 个编码 agent 写入端点与 MCP 配置
- 附 MCP 工具：检查硬件、拉取模型、启停本地服务

## 适用场景

- 本地跑开源模型给 Claude Code/Cursor 等编码 agent 当后端
- 用统一 API 在 Apple Silicon 与 NVIDIA/AMD GPU 上服务模型
- 通过 MCP 管理本地模型服务与硬件检查

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: TensorFold serves language models from a Zig binary on Apple Silicon, NVIDIA and AMD GPUs.
> L77: - **OpenAI & Anthropic API:** serves `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/messages`, an
> L59: permissions, and wires both the local TensorFold endpoint and `tensorfold mcp` across all five top coding agents:

## 星数曲线

```mermaid
xychart-beta
    title "ashhart/TensorFold 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2441 --> 2909
    line [2480, 2507, 2522, 2533, 2553, 2578, 2595, 2606, 2620, 2637, 2646, 2686, 2705, 2721, 2733, 2748, 2756, 2764, 2777, 2782, 2794, 2816, 2828, 2836, 2848, 2857, 2870]
```

2026-11-27 2,480 → 2026-12-26 2,870（+390）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3bc98abc9920` · [字段定义](../../DATASET.md)*
