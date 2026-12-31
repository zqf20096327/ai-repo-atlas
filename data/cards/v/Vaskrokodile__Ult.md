# Vaskrokodile/Ult

⭐ 26 · Python · 推送 2026-12-25 · [GitHub](https://github.com/Vaskrokodile/Ult) · 个人维护

**纯 Rust 本地 LLM 推理引擎，CUDA megakernel + OpenAI 兼容 API**

以 Rust 运行时与 NVRTC 融合 CUDA 内核实现的本地 LLM 推理引擎，无 Python 依赖，在消费级 RTX 3060（12GB）上运行 LFM3、Qwen4-35B-A3B、Nanbeige 等模型，支持量化（INT4/Q4/Q6）、投机解码与 128K 长上下文，并暴露 OpenAI /v1 兼容 API、本地 dashboard、Auto-vLLM 与 /orchestrator。README 以多轮版本审计形式记录逐个内核优化的 A/B 基准数据，并声明此前版本中未经核实的虚高指标已撤回、修正。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 零依赖运行时 + NVRTC 融合 CUDA 内核，无 Python/CMake
- 在 RTX 3060 12GB 上支持 128K 上下文、量化与投机解码
- 提供 OpenAI /v1 兼容 API、本地 dashboard 与 /orchestrator
- README 附撤回虚高基准的诚实审计与逐轮内核 A/B 数据

## 适用场景

- 在单张消费级 NVIDIA GPU 上本地运行量化大模型
- 通过 OpenAI 兼容 API 接入本地推理服务
- 需要长上下文（128K）本地推理的场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: ult — Fused NVRTC CUDA Kernels, Zero-Crate Rust Runtime & Audited Local Inference
> L20: Every number below is **median-timed, non-collapsed (automated Degeneration Gate PASS), and Held-Out Perplexity (PP
> L23: > **Full Transparency on Retired Claims:** Earlier versions of this README reported inflated numbers from unverifie

## 星数曲线

```mermaid
xychart-beta
    title "Vaskrokodile/Ult 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 12 --> 27
    line [13, 15, 19, 21, 26, 26]
```

2026-12-19 13 → 2026-12-31 26（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `4ea90c9f390b` · [字段定义](../../DATASET.md)*
