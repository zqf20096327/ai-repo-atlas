# ashhart/TensorFold

⭐ 2,908 · Zig · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/ashhart/TensorFold) · [官网](https://tensorfold.dev) · 个人维护

**为编码 agent 提供本地 LLM 服务的 Zig 推理引擎**

以 Zig 单二进制形式在 Apple Silicon、NVIDIA 与 AMD GPU 上本地运行语言模型：读取 checkpoint、分词请求并直接执行 Metal、CUDA 或 HIP 内核，serving 无需 Python 或 MLX 安装。提供终端聊天、OpenAI 与 Anthropic 兼容 API、MCP 工具，并可通过 `tensorfold setup` 一次配置五种主流编码 agent 的端点接入。安装提供 Homebrew、curl 校验的发布压缩包（macOS/Linux/Windows PowerShell）、ROCm/HIP 路径及源码构建选项。模型权重有各自许可。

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

- Zig 单二进制，直接执行 Metal/CUDA/HIP 内核，serving 无需 Python 或 MLX
- 提供 OpenAI 与 Anthropic 兼容 API（/v1/chat/completions、/v1/messages 等）
- tensorfold setup 一键接入 Claude Code、Codex、Cursor、OpenCode、Continue 五种编码 agent 并配置 MCP
- 内置基准（tensorfold bench）、模型增量更新与实验性 Living Weights 功能

## 适用场景

- 为编码 agent 提供本地模型端点，数据不出本机
- 在 Apple Silicon 或 NVIDIA/AMD GPU 上直接服务语言模型
- 用 MCP 让 agent 检查硬件、拉取模型、启停本地服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: TensorFold serves language models from a Zig binary on Apple Silicon, NVIDIA and AMD GPUs.
> L77: - **OpenAI & Anthropic API:** serves `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/messages`, an
> L78: - **MCP tools:** `tensorfold mcp` lets Claude Code, Codex, or Cursor inspect hardware, pull models, and start/stop 

## 星数曲线

```mermaid
xychart-beta
    title "ashhart/TensorFold 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2496 --> 2945
    line [2533, 2553, 2578, 2595, 2606, 2620, 2637, 2646, 2686, 2705, 2721, 2733, 2748, 2756, 2764, 2777, 2782, 2794, 2816, 2828, 2836, 2848, 2857, 2870, 2877, 2885, 2908]
```

2026-12-01 2,533 → 2026-12-30 2,908（+375）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ac60fa71fc90` · [字段定义](../../DATASET.md)*
