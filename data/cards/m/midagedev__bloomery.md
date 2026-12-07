# midagedev/bloomery

⭐ 82 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/midagedev/bloomery) · 个人维护

**让 MoE 大模型超出显存/内存也能运行的 Rust 推理服务器**

面向 mixture-of-experts 模型的 LLM 推理服务器，定位是 llama-server 的直接替代接口（drop-in），用 Rust 实现从 HTTP 服务到 CUDA 内核。核心机制是将路由专家分布在 GPU 与主机内存之间，并在运行时把高频专家搬上 GPU；内存不足时从 NVMe 分页。支持 GGUF 与部分 NVFP4/FP4 checkpoint 免转换加载，兼容 OpenAI 与 Anthropic HTTP API，提供量化工具、prompt 缓存与投机解码。提供 Linux/Windows/WSL2/DGX Spark/Apple Silicon(Metal) 安装包、Docker 镜像、Homebrew 及桌面应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 路由专家分布 GPU+主机内存，运行时高频专家上卡，可从 NVMe 分页
- 兼容 llama-server 的 HTTP API（OpenAI/Anthropic）、GGUF 与放置类参数（-ngl、--cpu-moe 等）
- bloomery-quantize 将 GGUF 路由专家量化为 IQ1_S/IQ2_XXS，输出与 llama-quantize 字节一致
- 面向 Agent 的 JSON 输出接口（--recommend/--dry-run），供 Claude Code 等调用

## 适用场景

- 在有限显存的 NVIDIA 卡或 Apple Silicon 上运行大于显存/内存的 MoE 模型
- 用现有 llama-server/OpenAI 客户端不改代码接入服务
- 让编程 Agent 自动探测本机可运行的模型并启动

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3:  bloomery is a fast LLM inference server for mixture-of-experts models that are larger than the GPU.
> L5:  A drop-in llama-server, in Rust from the HTTP server down to the CUDA kernels.
> L59: - **llama-server compatible.** The same HTTP API (OpenAI and Anthropic), GGUF files and flag spellings, including t

## 星数曲线

```mermaid
xychart-beta
    title "midagedev/bloomery 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-07"]
    y-axis "stars" 51 --> 84
    line [53, 61, 63, 64, 68, 73, 76, 77, 78, 77, 78, 80, 82, 82]
```

2026-11-07 53 → 2026-12-07 82（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2a5637c20c1e` · [字段定义](../../DATASET.md)*
