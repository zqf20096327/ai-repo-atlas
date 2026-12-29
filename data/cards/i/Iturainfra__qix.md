# Iturainfra/qix

⭐ 117 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Iturainfra/qix) · [官网](https://iturainfra.github.io/qix/) · 组织维护

**面向 GPU 服务器的 LLM 推理引擎：一条命令按 GPU 逐层自动选优**

通用 LLM 推理运行时：qix-serve 读取 GPU 与 checkpoint，自动选择并行布局、KV cache 容量、CUDA graph 与逐层 kernel（FlashInfer/FlashMLA/CUTLASS/DeepGEMM 及自研 CUDA/Triton kernel），无需手动调参。调度器、分页 KV 管理、批处理、HTTP 服务与 tokenizer 以 C++ 实现，Python 仅执行模型 forward pass。对外提供 OpenAI 兼容 API，支持流式、tool calls、结构化输出与 /metrics。README 声明为早期开源版本（Apache-2.0），各服务规则标注测量来源或 UNMEASURED；基准章节含一次正确性探针未全部通过的自述记录。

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

- 一条命令探测 GPU 与 checkpoint，自动生成服务方案（--dry-run 可预览）
- 逐层按 GPU 代际选择 kernel：FlashInfer、FlashMLA、CUTLASS、DeepGEMM 及自研 CUDA/Triton
- OpenAI 兼容 HTTP API：chat/completions、流式、tool calls、结构化输出、/metrics
- step loop（调度/分页 KV/批处理/HTTP server/tokenizer）运行在 C++，Python 仅做 forward pass

## 适用场景

- 在自有 NVIDIA GPU 服务器上一条命令启动兼容 OpenAI API 的模型服务
- 在 Kubernetes 集群用 Helm 或 manifest 部署推理服务
- 在 Vast.ai/RunPod 按小时租用 GPU 运行推理
- 在不手动调参的情况下为不同 GPU 代际自动匹配 kernel 与并行布局

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **qix** tunes itself to your GPU, layer by layer. One command, `qix-serve`, reads your GPUs and the checkpoint,
> L22: > **Status.** Early open-source release, licensed under the Apache License 2.0. Each serving rule names
> L34: - **Existing clients work.** OpenAI chat and completions, streaming, tool calls, structured output and `/metrics`.

## 星数曲线

```mermaid
xychart-beta
    title "Iturainfra/qix 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-29"]
    y-axis "stars" 116 --> 118
    line [117, 117]
```

2026-12-24 117 → 2026-12-29 117（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c22ba9bf2114` · [字段定义](../../DATASET.md)*
