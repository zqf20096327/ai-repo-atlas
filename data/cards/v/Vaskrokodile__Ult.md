# Vaskrokodile/Ult

⭐ 19 · Python · 推送 2026-12-19 · [GitHub](https://github.com/Vaskrokodile/Ult) · 个人维护

**面向单卡用户的本地 LLM 推理引擎（CUDA/Rust）+ 仪表盘**

以 Windows 环境为主的本地推理引擎：包含 AOT C++20/CUDA 13.3 内核库、零依赖 Pure Rust 运行时（经 nvcuda.dll 调用驱动）、Qwen4 MoE 三层 VRAM/RAM/SSD 混合引擎、Nanbeige Looped Transformer 引擎与量化 BPE tokenizer。基准数据经 2026-12-18 审计，README 公开列出了此前已撤回的虚高指标并区分 Exact 与 Lossy 模式。ult-desktop 分支提供 localhost 仪表盘、Tauri 桌面应用与 OpenAI /v1 网关。需 NVIDIA GPU（sm_86 起步）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- AOT C++20/CUDA 内核库（Persistent Megakernel、INT8 TC Prefill、Split-KV attention）
- Windows 零依赖 Pure Rust 推理运行时与 BPE tokenizer
- Qwen4-35B MoE 的 VRAM/RAM/SSD 三层混合加载与 Prefix Cache
- 仪表盘 + OpenAI /v1 兼容网关（ult-desktop 分支）

## 适用场景

- 在消费级 RTX GPU 上本地运行量化 MoE 大模型
- 通过 OpenAI 兼容 /v1 接口在本地提供推理服务
- 跟踪 GPU 内核审计与基准数据（51 份实验报告）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: ult — Fused NVRTC CUDA Kernels, Zero-Crate Rust Runtime & Audited Local Inference
> L44: ### 2. Localhost Dashboard, `/orchestrator` & OpenAI `/v1` Gateway (`ult-desktop` branch)
> L65: |**`ARCHITECTURE.md`**|Technical architecture — NVRTC + Rust `nvcuda.dll` driver stack, custom quant bit-layouts, a

## 星数曲线

```mermaid
xychart-beta
    title "Vaskrokodile/Ult 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 12 --> 20
    line [13, 15, 19]
```

2026-12-19 13 → 2026-12-21 19（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `df3a98176a1a` · [字段定义](../../DATASET.md)*
