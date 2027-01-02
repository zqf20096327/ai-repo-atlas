# Heman10x-NGU/llama.blood

⭐ 308 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Heman10x-NGU/llama.blood) · [官网](https://heman10x-ngu.github.io/llama.blood/) · 个人维护

**本地 LLM 推理引擎：Metal/CUDA 内核与多 Agent 共享前缀解码**

用 Blood 0.0.28 语言从零编写的 LLM 推理引擎，自带 Metal 与 CUDA/PTX 内核，零 Python/PyTorch 依赖；读取未修改的 GGUF 文件与 Inkling 2 Mini 原始权重。提供无网络代码的 CLI（macOS 1.3 MB 二进制）与在 127.0.0.1:8080 提供 OpenAI 和 Anthropic 兼容 API 的服务器；核心机制为共享前缀 KV 缓存解码，单线程组处理多 Agent 查询行，支持最多 64 个共享提示的并发 Agent。README 自述单流与大模型场景下 llama.cpp 更快。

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

- 自有 Metal 与 CUDA/PTX 内核，直接运行 GGUF（Llama 3.2/3.1、Qwen3、Mistral Nemo）
- 共享前缀 KV 缓存解码：16 个 Agent 的共享缓存读取从 16 次降为 2 次
- CLI 无网络代码：Blood 能力检查器拒绝网络调用，二进制扫描验证 0 网络符号
- 提供 OpenAI 与 Anthropic 兼容 API 服务器及 --kv-cache-dir 持久化选项

## 适用场景

- 在 Apple Silicon 或 NVIDIA GPU 上本地运行 GGUF 模型对话
- 多个 Agent 共享长系统提示时降低重复预填充开销
- 为 OpenAI/Anthropic SDK 或 Claude Code 提供本地 API 端点
- 对网络隔离有要求的本地推理环境（CLI 无网络代码）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L25: **`llama.blood`** is an LLM inference engine written in Blood `0.0.28`, with its own Metal and CUDA/PTX kernels (ze
> L60: **2. Serve the OpenAI and Anthropic APIs on `127.0.0.1:8080`**
> L118: The tables come from the files in `bench/results/`, which also hold the exact commands, every round, and the sprea

## 星数曲线

```mermaid
xychart-beta
    title "Heman10x-NGU/llama.blood 星数(近 6 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 109 --> 326
    line [127, 218, 274, 294, 308, 308]
```

2026-12-27 127 → 2027-01-02 308（+181）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `05d84f42ddff` · [字段定义](../../DATASET.md)*
