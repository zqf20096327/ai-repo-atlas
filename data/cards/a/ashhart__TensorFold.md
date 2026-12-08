# ashhart/TensorFold

⭐ 2,646 · Zig · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/ashhart/TensorFold) · [官网](https://tensorfold.dev) · 个人维护

**在 Apple Silicon 与 NVIDIA GPU 上以 Zig 二进制服务本地 LLM 的推理引擎**

TensorFold 用单个 Zig 二进制在 Metal 与 CUDA 后端上服务语言模型：读取 checkpoint、对请求分词并直接运行 Metal/CUDA kernel，服务端无需 Python 或 MLX 安装。提供 OpenAI 风格 chat/completions、completions、Responses 与 Anthropic Messages API，附 tensorfold chat 终端对话命令与 --check 快速验证流程。模型权重有独立许可证；Linux 需 glibc 2.28+ 与 NVIDIA 驱动 R580+（CUDA 13.0），Windows 需 Zig 0.17.0 从源码构建。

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

- 单 Zig 二进制服务模型，无需 Python 或 MLX 安装
- 支持 Metal（Apple Silicon）与 CUDA（NVIDIA）内核
- API 兼容 chat/completions、Responses 与 Anthropic Messages 格式
- 内置 tensorfold chat 终端流式对话与脚本管道用法

## 适用场景

- 在 Mac 或 NVIDIA GPU 本地起一个 OpenAI 兼容 API 服务
- 用一条命令在终端与本地模型对话
- 让 Claude Code 等编码代理连接本地推理服务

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
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1605 --> 2730
    line [1698, 1727, 1790, 1913, 2072, 2127, 2253, 2283, 2314, 2326, 2344, 2356, 2368, 2376, 2388, 2431, 2480, 2507, 2522, 2533, 2553, 2578, 2595, 2606, 2620, 2637, 2637]
```

2026-11-08 1,698 → 2026-12-08 2,637（+939）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f2ff1676253c` · [字段定义](../../DATASET.md)*
