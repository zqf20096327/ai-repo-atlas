# AEON-7/vllm-dflash

⭐ 53 · Python · Apache-2.0 · 推送 2026-11-13 · [GitHub](https://github.com/AEON-7/vllm-dflash) · [官网](https://huggingface.co/AEON-7) · 个人维护

**为 DGX Spark 预构建的 vLLM 容器，提供块扩散投机解码推理服务**

面向 NVIDIA DGX Spark（GB10 Blackwell）的预构建 vLLM Docker 镜像，服务一个 27B NVFP4 量化的混合注意力模型，通过 DFlash 块扩散投机解码（k=15）加速解码，并提供可选的 TurboQuant KV 缓存压缩扩展。暴露 OpenAI 兼容的 chat/completions 接口。README 给出硬件要求（Blackwell SM120/SM121、≥64 GB 内存、驱动 ≥580、Docker ≥25）、基准测试数据、配置环境变量与故障排查说明，仅支持 aarch64/Blackwell 硬件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DFlash 块扩散投机解码（k=15 draft tokens）
- NVFP4 量化与 AWQ 校准，使用 Blackwell FP4 tensor cores
- OpenAI 兼容端点：/v1/chat/completions、/v1/completions、/v1/models、/health
- 可选 TurboQuant KV 缓存压缩（4-bit key / 3-bit value）

## 适用场景

- 在 DGX Spark 上以 OpenAI 兼容 API 提供本地 27B 模型推理服务
- 多并发会话（16-128 路）下扩展 KV 缓存容量
- 代码/推理类工作负载的本地低延迟推理部署

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L47: A pre-built vLLM container tuned for **NVIDIA DGX Spark (GB10 Blackwell)**, serving
> L53: - **OpenAI-compatible** `/v1/chat/completions`, `/v1/completions`, `/v1/models`, `/health`
> L51: - **DFlash** block-diffusion speculative decoding (k=15) — 2–5× faster decode than vanilla vLLM depending on prompt

## 星数曲线

```mermaid
xychart-beta
    title "AEON-7/vllm-dflash 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 52 --> 54
    line [53, 53]
```

2026-11-11 53 → 2026-12-10 53（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `1b5dd892ea71` · [字段定义](../../DATASET.md)*
