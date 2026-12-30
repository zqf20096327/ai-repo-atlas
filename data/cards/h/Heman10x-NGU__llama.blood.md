# Heman10x-NGU/llama.blood

⭐ 274 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Heman10x-NGU/llama.blood) · [官网](https://heman10x-ngu.github.io/llama.blood/) · 个人维护

**Blood 语言重写的 llama.cpp 推理引擎：多 agent 共享前缀解码**

用 Blood 0.0.22 从零编写的 LLM 推理引擎，自带 Metal 与 CUDA 内核，读取 Hugging Face 未修改的 GGUF 文件（Llama 3.2/3.1、Qwen3，多种量化）。提供两个小体积二进制：685 KB 且无网络代码的 CLI，以及在本机 8080 端口提供 OpenAI 与 Anthropic 兼容 API 的 server。核心机制是共享前缀 KV cache 的组读解码：一个 GPU 线程组处理最多 8 个 agent 的查询行，最多支持 16 个 agent 共享一条长 prompt。支持 KV cache 落盘以加速重启后的首 token。限制：需要 Blood 编译器与 Apple Silicon 或 NVIDIA GPU，大模型（Qwen3 32B）单请求速度低于参考实现，PRs 欢迎补 Windows/Vulkan 支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 GPU 线程组让最多 8 个 agent 每步只读一次共享 KV cache，最多 16 个本地 agent
- 685 KB 零网络代码 CLI，server 提供 OpenAI 与 Anthropic 兼容 API
- KV cache 可落盘 SSD，重启后 3,106-token prompt 首 token 从 9.06 s 降至 0.42 s
- 每个内核与 NumPy、greedy token 与 llama-server b13707 对照验证

## 适用场景

- 在本机运行最多 16 个共享同一系统 prompt 的 agent
- 用 OpenAI/Anthropic SDK 或 Claude Code 连接本地推理服务
- Apple Silicon 或 NVIDIA GPU 上的本地 GGUF 推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **LLM inference written from scratch in Blood `0.0.22`, on Apple Metal and NVIDIA CUDA**
> L24: **`llama.blood`** is an LLM inference engine written in Blood `0.0.22`, with its own Metal and CUDA kernels. It is 
> L48: **2. Serve the OpenAI and Anthropic APIs on `127.0.0.1:8080`**

## 星数曲线

```mermaid
xychart-beta
    title "Heman10x-NGU/llama.blood 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 113 --> 288
    line [127, 218, 274]
```

2026-12-27 127 → 2026-12-30 274（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `73588bb72fb6` · [字段定义](../../DATASET.md)*
