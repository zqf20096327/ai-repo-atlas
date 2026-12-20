# Iturintel/qix

⭐ 117 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Iturintel/qix) · [官网](https://iturintel.github.io/qix/) · 组织维护

**给开发者在自有 GPU 上自动调优部署大模型推理服务的引擎**

以 OpenAI 兼容 HTTP API 提供模型推理服务：启动时读取 GPU 与 checkpoint，自动选择并行布局、KV cache 大小、CUDA graph 与逐层 kernel（FlashInfer、FlashMLA、CUTLASS、DeepGEMM 及自有 CUDA/Triton kernel），无需手工设参，`--dry-run` 可先打印部署计划。调度器、分页 KV、批处理、HTTP 服务与 tokenizer 运行在 C++，Python 只执行模型前向。README 声明为早期开源版本，支持 Linux x86_64 与 Ampere 至 Blackwell 的 NVIDIA GPU。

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

- 按 GPU 代际逐层自动选择 kernel，无需手工调参
- OpenAI 兼容 API，支持流式、tool calls、结构化输出与 /metrics
- 提供 Docker、Helm、K8s manifest、安装脚本、deb/rpm、pip/uv、云镜像等多种部署通道
- 支持 Llama、Qwen、DeepSeek MLA、gpt-oss、Kimi 等模型族与 bf16/FP8/MXFP4 等格式

## 适用场景

- 在自有 NVIDIA GPU 服务器上一条命令起推理服务
- 在 Kubernetes 集群中以 Helm 部署大模型服务
- 用 --dry-run 预估某节点上的部署方案

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **qix** tunes itself to your GPU, layer by layer. One command, `qix-serve`, reads your GPUs and the checkpoint,
> L17: pass. A model starts with no hand-set flags, and existing clients connect over an OpenAI-compatible
> L27: - **The step loop is C++.** The scheduler, the paged KV block manager, the batch assembler, the HTTP server, the

## 星数曲线

```mermaid
xychart-beta
    title "Iturintel/qix 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 93 --> 119
    line [95, 101, 105, 107, 109, 111, 115, 117, 117]
```

2026-12-03 95 → 2026-12-20 117（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `43f52e146226` · [字段定义](../../DATASET.md)*
