# Iturainfra/qix

⭐ 117 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Iturainfra/qix) · [官网](https://iturainfra.github.io/qix/) · 组织维护

**面向 GPU 的 LLM 推理引擎，逐层自动调优并提供 OpenAI 兼容 API**

qix 是一个本地大模型推理引擎：`qix-serve` 读取 GPU 与 checkpoint，自动选择并行布局、KV cache 大小、CUDA graph 与各层 kernel（来自 FlashInfer、FlashMLA、CUTLASS、DeepGEMM 及自有 CUDA/Triton kernel）。调度器、分页 KV 管理、批处理、HTTP server 与 tokenizer 运行在 C++，Python 仅执行模型 forward。支持 OpenAI chat/completions、流式、工具调用、结构化输出与 /metrics。提供 Docker、Helm、apt/dnf 包、pip/uv、安装脚本、云镜像与 Vast.ai/RunPod 等多种运行方式；要求 Linux x86_64 与 Ampere 起 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无需手工调参：自动探测 GPU 与 checkpoint 并选择布局、KV 池与 kernel
- C++ step loop（调度、分页 KV、批处理、HTTP server），Python 仅跑 forward
- OpenAI 兼容 HTTP API，支持流式、工具调用、结构化输出与 /metrics
- README 附带与 vLLM/SGLang 的基准测试数据与复测脚本

## 适用场景

- 在自有 NVIDIA GPU 服务器上部署大模型推理服务
- 为 coding-agent 多会话负载提供高并发推理
- 用 --dry-run 先查看 GPU 上的部署方案再启动

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **qix** tunes itself to your GPU, layer by layer. One command, `qix-serve`, reads your GPUs and the checkpoint,
> L17: pass. A model starts with no hand-set flags, and existing clients connect over an OpenAI-compatible
> L22: > **Status.** Early open-source release, licensed under the Apache License 2.0. Each serving rule names

## 星数曲线

```mermaid
xychart-beta
    title "Iturainfra/qix 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-31"]
    y-axis "stars" 116 --> 118
    line [117, 117]
```

2026-12-24 117 → 2026-12-31 117（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1e264388c21a` · [字段定义](../../DATASET.md)*
