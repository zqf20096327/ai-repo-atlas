# ashhart/TensorFold

⭐ 2,816 · Zig · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/ashhart/TensorFold) · [官网](https://tensorfold.dev) · 个人维护

**用 Zig 二进制在 Apple Silicon/NVIDIA/AMD GPU 上本地服务语言模型的推理引擎**

TensorFold 从单个 Zig 二进制提供本地 LLM 服务：读取 checkpoint、对请求分词、直接运行 Metal、CUDA 或 HIP 内核，服务过程无需 Python 或 MLX 安装。提供终端聊天、OpenAI/Anthropic 兼容 API 端点（/v1/chat/completions、/v1/messages 等）与 MCP 工具，可一条命令将本地端点接入五个编码 agent。模型权重有独立许可；Apache-2.0 许可。支持 macOS Homebrew、curl 归档、Windows PowerShell 与 Linux ROCm/HIP 安装路径。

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

- 单 Zig 二进制直接运行 Metal/CUDA/HIP 内核，无需 Python 或 MLX
- 提供 OpenAI 与 Anthropic 兼容 API 端点及 /v1/models
- tensorfold setup 一条命令接入 Claude Code/Codex/Cursor/OpenCode/Continue 五个编码 agent（含 MCP）
- tensorfold mcp 可检查硬件、拉取模型、启停本地服务

## 适用场景

- 在 Apple Silicon 上本地服务模型并接入编码 agent
- 通过 OpenAI 兼容端点调用本地模型
- 用 MCP 让编码 agent 管理本地模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: TensorFold serves language models from a Zig binary on Apple Silicon, NVIDIA and AMD GPUs.
> L77: - **OpenAI & Anthropic API:** serves `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/messages`, an

## 星数曲线

```mermaid
xychart-beta
    title "ashhart/TensorFold 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2324 --> 2860
    line [2368, 2376, 2388, 2431, 2480, 2507, 2522, 2533, 2553, 2578, 2595, 2606, 2620, 2637, 2646, 2686, 2705, 2721, 2733, 2748, 2756, 2764, 2777, 2782, 2794, 2816]
```

2026-11-22 2,368 → 2026-12-21 2,816（+448）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `776ef7f9db09` · [字段定义](../../DATASET.md)*
