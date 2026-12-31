# Iturainfra/qix

⭐ 117 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Iturainfra/qix) · [官网](https://iturainfra.github.io/qix/) · 组织维护

**按 GPU 逐层自调优的大模型推理服务引擎**

面向自建 GPU 服务器的 LLM 推理运行时：启动时读取 GPU 型号与模型 checkpoint，自动选择并行布局、KV cache 容量、CUDA graph 与逐层 kernel（FlashInfer/FlashMLA/CUTLASS/DeepGEMM 及自带 CUDA/Triton kernel）。调度、分页 KV、批处理、HTTP 服务与 tokenizer 在 C++ 中运行，Python 仅执行模型 forward。提供 OpenAI 兼容 API，支持 Docker、Helm、deb/rpm、pip/uv、云镜像等多种部署通道。README 自述为早期开源版本，部分基准测试中存在正确性探测未全部通过的情况。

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

- 一条命令探测 GPU 与 checkpoint，自动生成并行布局与 KV cache 配置，--dry-run 可仅打印方案
- 逐层按 GPU 代际选择 kernel（Ampere 到 Blackwell Ultra）
- OpenAI 兼容 API：chat/completions、流式、tool calls、结构化输出与 /metrics
- 部署通道覆盖 Docker、Kubernetes/Helm、deb/rpm、pip/uv、安装脚本与云镜像

## 适用场景

- 在自有 NVIDIA GPU 服务器上以一条命令起 LLM 服务
- 用 OpenAI 兼容 API 接入现有客户端与 coding-agent 工作流
- 在 Kubernetes 集群中以 Helm 部署多 GPU 模型服务
- 按小时租用 GPU（Vast.ai/RunPod）运行推理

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `dc9615dd6855` · [字段定义](../../DATASET.md)*
