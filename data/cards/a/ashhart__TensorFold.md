# ashhart/TensorFold

⭐ 2,857 · Zig · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/ashhart/TensorFold) · [官网](https://tensorfold.dev) · 个人维护

**给开发者在本地 GPU 上运行语言模型服务**

用 Zig 编写的本地 LLM 推理服务引擎：读取模型检查点，对请求分词，直接运行 Metal、CUDA 或 HIP 内核，在 Apple Silicon、NVIDIA 与 AMD GPU 上提供推理服务，无需安装 Python 或 MLX。支持 OpenAI 与 Anthropic 格式的 API 端点、终端聊天、MCP 工具，并可一键把本地端点写入五个主流编程代理的配置。提供 Homebrew、发布压缩包与源码构建等安装方式，权重许可由模型自身决定。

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

- 单一 Zig 二进制在 Metal/CUDA/HIP 内核上运行模型，无需 Python 或 MLX
- 提供 OpenAI 与 Anthropic 兼容 API 端点（/v1/chat/completions、/v1/messages 等）
- tensorfold setup 一键为五个编程代理写入端点与 MCP 配置
- tensorfold mcp 支持代理检查硬件、拉取模型、启停本地服务器

## 适用场景

- 在本机 GPU 上持久化运行本地模型并接入编程代理
- 用兼容 API 端点替换云端模型调用做本地开发
- 通过 MCP 让 Claude Code 等代理管理本地模型服务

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
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2389 --> 2899
    line [2431, 2480, 2507, 2522, 2533, 2553, 2578, 2595, 2606, 2620, 2637, 2646, 2686, 2705, 2721, 2733, 2748, 2756, 2764, 2777, 2782, 2794, 2816, 2828, 2836, 2848, 2857]
```

2026-11-26 2,431 → 2026-12-25 2,857（+426）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `551392e8bb65` · [字段定义](../../DATASET.md)*
