# ashhart/TensorFold

⭐ 2,794 · Zig · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/ashhart/TensorFold) · [官网](https://tensorfold.dev) · 个人维护

**Zig 单二进制 LLM 本地推理服务：Mac/NVIDIA/AMD GPU 运行模型并接入编码 Agent**

以 Zig 编译的单一二进制提供本地语言模型服务：读取 checkpoint、对请求分词，直接运行 Metal/CUDA/HIP kernel，无需 Python 或 MLX。支持持久化本地服务、终端聊天，提供 OpenAI 与 Anthropic 兼容 API 端点及 MCP 工具；`tensorfold setup` 可将本地端点与 MCP 写入五个主流编码 Agent 的配置，支持原子写入与回滚。模型权重有独立许可；Linux NVIDIA 需 glibc 2.28+ 与驱动 R580+（CUDA 13.0）。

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

- 单二进制服务模型，无需 Python/MLX 环境
- 兼容 OpenAI 与 Anthropic API 端点（/v1/chat/completions、/v1/messages 等）
- 内置 MCP 工具：检查硬件、拉取模型、启停本地服务
- 一条命令为五个编码 Agent 配置本地端点与 MCP

## 适用场景

- 在 Apple Silicon/NVIDIA/AMD GPU 上本地运行并服务语言模型
- 让 Claude Code/Codex/Cursor 等编码 Agent 指向本地模型端点
- 终端内直接与本地模型流式对话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: TensorFold serves language models from a Zig binary on Apple Silicon, NVIDIA and AMD GPUs.
> L77: - **OpenAI & Anthropic API:** serves `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/messages`, an

## 星数曲线

```mermaid
xychart-beta
    title "ashhart/TensorFold 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2313 --> 2837
    line [2356, 2368, 2376, 2388, 2431, 2480, 2507, 2522, 2533, 2553, 2578, 2595, 2606, 2620, 2637, 2646, 2686, 2705, 2721, 2733, 2748, 2756, 2764, 2777, 2782, 2794]
```

2026-11-21 2,356 → 2026-12-20 2,794（+438）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fb03166ee46e` · [字段定义](../../DATASET.md)*
