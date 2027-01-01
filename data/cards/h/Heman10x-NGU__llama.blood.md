# Heman10x-NGU/llama.blood

⭐ 308 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Heman10x-NGU/llama.blood) · [官网](https://heman10x-ngu.github.io/llama.blood/) · 个人维护

**为多 Agent 共享前缀场景重写的本地 LLM 推理引擎（Metal/CUDA）**

用 Blood 语言从零实现的 LLM 推理引擎，自带 Metal 与 CUDA/PTX kernel，无 Python/PyTorch 依赖。读取未修改的 GGUF 文件（Llama 3.2/3.1、Qwen3、Mistral Nemo）及 Inkling 2 Mini 原始权重，提供离线 CLI 与 OpenAI/Anthropic 兼容 API server。核心机制为共享前缀 KV cache 批量解码：单个 GPU 线程组同时处理最多 8 个 Agent 的查询行，减少共享缓存重复读取。面向需要在本地运行多 Agent 推理的开发者；限制：Qwen3 32B 等大模型单流吞吐低于 llama.cpp，Inkling 2 模型暂不支持 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 Metal 与 CUDA/PTX kernel，二进制仅 1.3/2.0 MB
- 共享前缀 KV cache 批量解码，最多 64 个并发 Agent
- CLI 无网络代码，编译期拒绝网络调用并扫描二进制验证
- 提供 OpenAI 与 Anthropic 兼容 API server 及 SSD KV cache 持久化

## 适用场景

- 多 Agent 共享长 system prompt 的本地推理服务
- 通过 OpenAI/Anthropic SDK 接入本地模型
- 为 Claude Code 等工具配置本地模型后端
- 在 Apple Silicon 或 NVIDIA GPU 上离线运行 GGUF 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **LLM inference written from scratch in Blood `0.0.25`, on Apple Metal and NVIDIA CUDA**
> L5: Reads GGUF files and raw Inkling 2 Mini checkpoints · A CLI with no network code · An OpenAI and Anthropic API serve
> L25: **`llama.blood`** is an LLM inference engine written in Blood `0.0.25`, with its own Metal and CUDA/PTX kernels (ze

## 星数曲线

```mermaid
xychart-beta
    title "Heman10x-NGU/llama.blood 星数(近 5 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 109 --> 326
    line [127, 218, 274, 294, 308]
```

2026-12-27 127 → 2027-01-01 308（+181）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f59c3ad10db6` · [字段定义](../../DATASET.md)*
