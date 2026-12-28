# TheApathy/flux-engine

⭐ 22 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/TheApathy/flux-engine) · [官网](https://theapathy.github.io/flux-engine/) · 个人维护

**面向 Blackwell GPU 的 Rust 原生 LLM 推理引擎与服务端**

以 Rust 编写、附带自研 Blackwell CUDA/PTX 内核的 LLM 推理服务器，推理二进制不依赖 Python 运行时。提供 OpenAI 与 Anthropic 兼容 API、Ollama 模型发现端点、SSE 流式与连续批处理，支持 DFlash2/MTP 投机解码、NVFP4/FP8/QTIP 量化、radix 前缀缓存、结构化输出、Prometheus 指标及 TUI/Web UI。针对 GB10（DGX Spark）与 SM120（RTX PRO 6000 等）编译专用内核，亦列出 SM103、Apple Metal、Vulkan/WebGPU 后端；README 以基准数据表为主，未含面向普通用户的安装说明。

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

- OpenAI / Anthropic 兼容 API 加 Ollama 模型发现端点
- NVFP4、FP8、QTIP 量化与 DFlash2/MTP 投机解码
- 针对 GB10 与 SM120 编译的专用 CUDA/PTX 内核
- Z3/TLA+ 形式化校验与 SLSA L3 供应链证明

## 适用场景

- 在 DGX Spark 或 RTX PRO 6000 上本地部署大模型推理服务
- 为已有应用提供 OpenAI/Anthropic 兼容的本地推理端点
- 需要长上下文（1M 级）推理的场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Self-contained Rust + custom Blackwell CUDA/PTX LLM inference server.
> L22: - **Drop-In Serving, Zero-Decode Decisions & Operations:** OpenAI (`/v1/chat/completions`, `/v1/responses`), Anthro

## 星数曲线

```mermaid
xychart-beta
    title "TheApathy/flux-engine 星数(近 12 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-27", "2026-12-28"]
    y-axis "stars" 3 --> 23
    line [4, 6, 10, 13, 15, 17, 18, 19, 20, 21, 22, 22]
```

2026-12-06 4 → 2026-12-28 22（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f9d0f635be2a` · [字段定义](../../DATASET.md)*
