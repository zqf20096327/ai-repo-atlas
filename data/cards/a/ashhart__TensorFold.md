# ashhart/TensorFold

⭐ 2,637 · Zig · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/ashhart/TensorFold) · [官网](https://tensorfold.dev) · 个人维护

**Zig 单二进制 LLM 推理服务引擎，支持 Metal 与 CUDA**

用 Zig 编写的语言模型推理与服务引擎：读取 checkpoint、对请求分词，并直接运行 Metal 或 CUDA kernel，在 Apple Silicon 与 NVIDIA GPU 上提供模型服务，不依赖 Python 或 MLX。提供 OpenAI 风格 chat/completions、completions、Responses 与 Anthropic Messages API，附带 tensorfold chat 终端聊天命令与 Mac 应用。Windows 需 Zig 0.17.0 与 CUDA 13.0 从源码构建。以 Apache-2.0 许可发布，模型权重有各自许可。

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
- 直接运行 Metal/CUDA kernel，覆盖 Apple Silicon 与 NVIDIA GPU
- API 同时提供 chat/completions、Responses 与 Anthropic Messages 格式
- 实验性 Living Weights：向运行中的模型权重写入新事实

## 适用场景

- 在 Mac 上用 brew 一条命令拉起本地模型服务并测试推理
- 为本地代码代理（如 Claude Code）提供可缓存的本地推理端点
- 在 NVIDIA GPU 服务器上以 bearer 凭证方式提供模型 API

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: TensorFold serves language models from a Zig binary on Apple Silicon and NVIDIA GPUs.
> L9: The engine reads checkpoints, tokenizes requests and runs Metal or CUDA kernels directly.
> L60: The API also serves completions, Responses and Anthropic Messages. `/v1/models` lists the served name.

## 星数曲线

```mermaid
xychart-beta
    title "ashhart/TensorFold 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1347 --> 2754
    line [1464, 1698, 1727, 1790, 1913, 2072, 2127, 2253, 2283, 2314, 2326, 2344, 2356, 2368, 2376, 2388, 2431, 2480, 2507, 2522, 2533, 2553, 2578, 2595, 2606, 2620, 2637]
```

2026-11-07 1,464 → 2026-12-07 2,637（+1,173）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `51e018ede30a` · [字段定义](../../DATASET.md)*
