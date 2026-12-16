# ashhart/TensorFold

⭐ 2,764 · Zig · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/ashhart/TensorFold) · [官网](https://tensorfold.dev) · 个人维护

**本地 LLM 推理服务器：Apple Silicon/NVIDIA/AMD GPU 上提供 OpenAI 风格 API**

以 Zig 编写的单一二进制提供语言模型推理服务，读取检查点、对请求分词并直接运行 Metal、CUDA 或 HIP 内核，无需 Python 或 MLX 环境。按机器自动选择目录模型并下载固定检查点，提供 /v1/chat/completions、completions、Responses 及 Anthropic Messages 接口，支持流式输出、终端聊天命令、MCP 工具接入编码助手，并含实验性的权重内新知识注入与控制向量引导。Apache-2.0 许可。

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

- Zig 单二进制服务，无需 Python 或 MLX 安装
- 同时支持 Metal、CUDA 与 HIP 三类 GPU 内核
- 兼容 OpenAI 风格与 Anthropic Messages API
- 提供 MCP 工具供 Claude Code/Codex/Cursor 管理本地模型与服务

## 适用场景

- 在 Apple Silicon 或 NVIDIA/AMD GPU 上本地运行语言模型并通过 HTTP API 调用
- 让 AI 编码助手通过 MCP 发现模型、启停本地推理服务
- 在终端用一条命令与本地模型流式对话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: TensorFold serves language models from a Zig binary on Apple Silicon, NVIDIA and AMD GPUs.
> L9: The engine reads checkpoints, tokenizes requests and runs Metal, CUDA or HIP kernels directly.
> L85: `tensorfold mcp` lets an AI coding assistant such as Claude Code, Codex or Cursor describe this machine, list and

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `30596014f9f6` · [字段定义](../../DATASET.md)*
