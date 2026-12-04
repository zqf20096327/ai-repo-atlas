# ashhart/TensorFold

⭐ 2,595 · Zig · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/ashhart/TensorFold) · [官网](https://tensorfold.dev) · 个人维护

**用 Zig 二进制在 Metal/CUDA 上伺服语言模型的推理引擎**

TensorFold 以单一 Zig 二进制在 Apple Silicon 与 NVIDIA GPU 上运行并伺服语言模型：读取检查点、对请求分词、直接执行 Metal 或 CUDA 内核，无需 Python 或 MLX 环境。提供 OpenAI 风格的 chat/completions、completions、Responses 与 Anthropic Messages API 端点，内置 tensorfold chat 终端聊天命令。macOS 走 Homebrew 安装，Linux 需 glibc 2.28+ 与 NVIDIA 驱动 R580+，Windows 需 Zig 与 CUDA 13.0 从源码构建。模型权重有各自许可。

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

- 单 Zig 二进制伺服，无 Python/MLX 依赖
- API 同时提供 chat/completions、completions、Responses 与 Anthropic Messages 端点
- tensorfold chat 一条命令启动伺服、流式回复并在结束后停止服务
- 实验性 Living Weights：向运行中的模型权重注入新事实

## 适用场景

- 在 Apple Silicon 或 NVIDIA GPU 上本地伺服语言模型
- 为 Claude Code 等客户端提供可指向的本地推理服务
- 脚本中通过一条命令与本地模型对话获取回复

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: TensorFold serves language models from a Zig binary on Apple Silicon and NVIDIA GPUs.
> L9: The engine reads checkpoints, tokenizes requests and runs Metal or CUDA kernels directly.
> L60: The API also serves completions, Responses and Anthropic Messages. `/v1/models` lists the served name.

## 星数曲线

```mermaid
xychart-beta
    title "ashhart/TensorFold 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1351 --> 2708
    line [1561, 1585, 1464, 1698, 1727, 1790, 1913, 2072, 2127, 2253, 2283, 2314, 2326, 2344, 2356, 2368, 2376, 2388, 2431, 2480, 2507, 2522, 2533, 2553, 2578, 2595]
```

2026-11-01 1,561 → 2026-12-04 2,595（+1,034）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5cda3c178153` · [字段定义](../../DATASET.md)*
