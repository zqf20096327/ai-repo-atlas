# Iturintel/qix

⭐ 117 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Iturintel/qix) · [官网](https://iturintel.github.io/qix/) · 组织维护

**面向 NVIDIA GPU 的 LLM 推理服务引擎，自动调优部署**

IturAI 开源的 LLM 推理引擎：`qix-serve` 命令读取 GPU 与 checkpoint，自动选择并行布局、KV cache 大小、CUDA graph 与每层内核（FlashInfer/FlashMLA/CUTLASS/DeepGEMM 及自有 CUDA/Triton 内核）。步进循环（调度器、分页 KV、批处理、HTTP 服务器、tokenizer）用 C++ 实现，Python 仅执行模型前向。提供 OpenAI 兼容 HTTP API、/metrics 与插件 ABI。要求 Linux x86_64、NVIDIA GPU（Ampere 至 Blackwell Ultra）。README 注明为早期开源版本，无内置认证与 TLS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 启动时自动探测 GPU 与 checkpoint，生成服务配置，无需手工调参，支持 --dry-run 打印方案
- 步进循环以 C++ 实现，内核按 GPU 世代逐层选择（FlashInfer、FlashMLA、CUTLASS、DeepGEMM 等）
- OpenAI 兼容 API，支持流式、工具调用、结构化输出与 /metrics
- 多种部署途径：PyPI wheel、容器镜像、.deb/.rpm、Helm/Kubernetes、安装脚本、Google Cloud VM 镜像

## 适用场景

- 在自己的 NVIDIA GPU 服务器上部署 LLM 推理服务
- 用现有 OpenAI 兼容客户端接入本地模型
- 在多 GPU 节点上运行多并发编码代理会话的推理负载

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **qix** tunes itself to your GPU, layer by layer. One command, `qix-serve`, reads your GPUs and the checkpoint,
> L22: > **Status.** Early open-source release, licensed under the Apache License 2.0. Each serving rule names
> L34: - **Existing clients work.** OpenAI chat and completions, streaming, tool calls, structured output and `/metrics`.

## 星数曲线

```mermaid
xychart-beta
    title "Iturintel/qix 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18"]
    y-axis "stars" 93 --> 119
    line [95, 101, 105, 107, 109, 111, 115, 117]
```

2026-12-03 95 → 2026-12-18 117（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a66175f9b2b0` · [字段定义](../../DATASET.md)*
