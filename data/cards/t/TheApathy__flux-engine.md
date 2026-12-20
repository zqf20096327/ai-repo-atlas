# TheApathy/flux-engine

⭐ 20 · Rust · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/TheApathy/flux-engine) · [官网](https://theapathy.github.io/flux-engine/) · 个人维护

**面向 Blackwell GPU 的 Rust 本地 LLM 推理服务器**

以 Rust 编写、零 Python 依赖的 LLM 推理服务器，针对 NVIDIA GB10（DGX Spark）与 SM120 显卡编译定制 CUDA/PTX 内核。提供 OpenAI 与 Anthropic 兼容 API 及 Ollama 模型发现端点，支持 SSE 流式、连续批处理、NVFP4/FP8/BF16 精度、DFlash2 推测解码、radix 前缀缓存、结构化输出（xgrammar）、Prometheus 指标与 TUI/Web UI。基于 atlas 项目经 TheApassy/apathy-atlas 独立维护，AGPL-3.0 授权，附带 Z3 SMT 证明与供应链签名产物。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 Rust 二进制推理服务，无 Python 运行时依赖
- OpenAI/Anthropic 兼容 API + Ollama 模型发现端点
- 支持 NVFP4/FP8/BF16 精度与 DFlash2/Native-MTP 推测解码
- 19 个 Z3 SMT 证明与 SLSA L3、Cosign 签名供应链

## 适用场景

- 在 DGX Spark (GB10) 或 RTX PRO 6000 上本地部署大模型推理
- 为现有 OpenAI/Anthropic API 客户端提供本地推理后端
- 需要结构化 JSON 输出与长上下文（1M 级）的推理服务
- 部署带 Prometheus 指标与 TUI 的自托管推理服务器

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Self-contained Rust + custom Blackwell CUDA/PTX LLM inference server.
> L22: - **Drop-In Serving & Operations:** OpenAI (`/v1/chat/completions`, `/v1/responses`), Anthropic (`/v1/messages`), a
> L21: - **Native Rust + Blackwell CUDA/PTX:** Single native inference binary (`flux-server` has zero Python runtime depen

## 星数曲线

```mermaid
xychart-beta
    title "TheApathy/flux-engine 星数(近 10 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 3 --> 21
    line [4, 6, 10, 13, 15, 17, 18, 19, 20, 20]
```

2026-12-06 4 → 2026-12-20 20（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `de4652f08d8e` · [字段定义](../../DATASET.md)*
