# TheApathy/flux-engine

⭐ 21 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/TheApathy/flux-engine) · [官网](https://theapathy.github.io/flux-engine/) · 个人维护

**面向 Blackwell GPU 的 Rust/CUDA 本地 LLM 推理服务器**

基于 Rust 与自研 Blackwell CUDA/PTX 内核的独立维护推理引擎（fork 自 atlas 项目），以单一原生二进制 flux-server 提供服务，推理路径零 Python 依赖。提供 OpenAI 与 Anthropic 兼容 API 及 Ollama 模型发现端点，支持连续批处理、投机解码（MTP/DFlash2）、NVFP4/FP8/QTIP 量化、radix 前缀缓存、结构化输出、Prometheus 指标、TUI 与 Web UI。目标硬件限定 NVIDIA GB10（DGX Spark）与 SM120（RTX 50/PRO 5000/6000），另含 SM103、Apple Metal、WebGPU 后端；附 Z3/TLA+ 形式化验证与签名供应链。AGPL-3.0-only 许可。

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

- 单文件 Rust 原生推理服务器，推理二进制零 Python 依赖
- OpenAI/Anthropic 兼容 API 与 Ollama 发现端点，含 SSE 流式与连续批处理
- NVFP4/FP8/QTIP 量化与 DFlash2 投机解码、MTP 验证
- 19 个 Z3 SMT 证明与 CI 零溢出 PTX/SASS 门禁的形式化保障

## 适用场景

- 在 DGX Spark 或 RTX PRO 6000 上本地部署 Qwen 等开源模型
- 为使用 OpenAI/Anthropic API 的客户端提供本地兼容推理端点
- 多卡 Spark 集群上的 1M 级上下文长文本处理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  Self-contained Rust + custom Blackwell CUDA/PTX LLM inference server.
> L6:  Zero Python in the inference binary · OpenAI &amp; Anthropic-compatible API (+ Ollama discovery) · Formally checked
> L22: - **Drop-In Serving, Zero-Decode Decisions & Operations:** OpenAI (`/v1/chat/completions`, `/v1/responses`), Anthro

## 星数曲线

```mermaid
xychart-beta
    title "TheApathy/flux-engine 星数(近 11 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-25"]
    y-axis "stars" 3 --> 22
    line [4, 6, 10, 13, 15, 17, 18, 19, 20, 21, 21]
```

2026-12-06 4 → 2026-12-25 21（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7d284e33de31` · [字段定义](../../DATASET.md)*
