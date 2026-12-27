# Heman10x-NGU/llama.blood

⭐ 218 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Heman10x-NGU/llama.blood) · [官网](https://heman10x-ngu.github.io/llama.blood/) · 个人维护

**共享前缀多 agent 场景的本地 LLM 推理引擎（Metal/CUDA）**

以 Blood 语言 0.0.22 从零实现的 LLM 推理引擎，自带 Metal 与 CUDA kernel，读取 Hugging Face 的未修改 GGUF 文件（Llama 3.2/3.1、Qwen3）。核心机制是一个 GPU 线程组处理最多 8 个 agent 的查询行，使共享 KV cache 每步只需读取一次（16 个 agent 读两次）。产物为两个小二进制：685 KB 无网络代码的 CLI 与提供 OpenAI/Anthropic API 的 1.5 MB server，KV cache 可落盘 SSD。限制：单用户 HTTP 场景 llama-server 更快，Qwen3 32B 上引擎单测慢于 llama.cpp；支持平台为 Apple Silicon macOS 15+ 与带 NVIDIA GPU 的 x86-64 Linux。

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

- 共享 KV cache 机制：1-8 个 agent 每步读一次缓存，最多支持 16 个共享前缀 agent
- 685 KB CLI 二进制无网络代码，server 提供 OpenAI 与 Anthropic API
- KV cache 可存 SSD，示例中 3,106-token prompt 首 token 从 9.06 s 降至 0.42 s
- 提供与 llama.cpp b13707 与 vLLM 0.36.0 的基准测试及原始数据文件

## 适用场景

- 多个 agent 共享同一长系统提示词的本地推理部署
- 通过 OpenAI/Anthropic 兼容 API 在本地跑 GGUF 模型
- 把 Claude Code 接到本地模型端点上运行
- 在 Apple Silicon 或 H100/L4 上做共享前缀批量解码

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **LLM inference written from scratch in Blood `0.0.22`, on Apple Metal and NVIDIA CUDA**
> L23: **`llama.blood`** is an LLM inference engine written in Blood `0.0.22`, with its own Metal and CUDA kernels. It is 
> L47: **2. Serve the OpenAI and Anthropic APIs on `127.0.0.1:8080`**


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `79141a098ee3` · [字段定义](../../DATASET.md)*
