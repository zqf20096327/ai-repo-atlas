# ashhart/TensorFold

⭐ 2,782 · Zig · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/ashhart/TensorFold) · [官网](https://tensorfold.dev) · 个人维护

**本地 LLM 推理引擎：为编码 Agent 提供本地模型服务**

以 Zig 二进制形式在 Apple Silicon、NVIDIA 与 AMD GPU 上提供语言模型推理服务：读取 checkpoint、对请求分词并直接运行 Metal/CUDA/HIP 内核，服务端无需 Python 或 MLX。支持终端聊天、OpenAI/Anthropic 兼容 API 端点与 MCP 工具；`tensorfold setup` 可自动接线 Claude Code、Codex、Cursor、OpenCode、Continue 五种编码 Agent，并保留既有配置、原子写入。安装提供 Homebrew、curl 校验发布包（v1.4.5）及源码构建选项。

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

- Zig 单二进制运行 Metal/CUDA/HIP 内核，无需 Python 或 MLX 环境
- 提供 OpenAI 与 Anthropic 兼容 API 端点（/v1/chat/completions、/v1/messages 等）
- 一键接线五种编码 Agent 并配置 MCP 工具（inspect 硬件、拉取模型、启停服务）
- Living Weights（实验性）：在运行中的模型权重中教授新事实

## 适用场景

- 为 Claude Code/Cursor 等编码 Agent 接入本地模型服务
- 在 Apple Silicon 上离线运行聊天模型并通过终端对话
- 统一管理本地模型的下载、启动与停止

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: TensorFold serves language models from a Zig binary on Apple Silicon, NVIDIA and AMD GPUs.
> L77: - **OpenAI & Anthropic API:** serves `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/messages`, an

## 星数曲线

```mermaid
xychart-beta
    title "ashhart/TensorFold 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2281 --> 2822
    line [2326, 2344, 2356, 2368, 2376, 2388, 2431, 2480, 2507, 2522, 2533, 2553, 2578, 2595, 2606, 2620, 2637, 2646, 2686, 2705, 2721, 2733, 2748, 2756, 2764, 2777]
```

2026-11-19 2,326 → 2026-12-18 2,777（+451）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `81a4e72be18b` · [字段定义](../../DATASET.md)*
