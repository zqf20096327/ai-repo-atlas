# Vaskrokodile/Ult

⭐ 21 · Python · 推送 2026-12-25 · [GitHub](https://github.com/Vaskrokodile/Ult) · 个人维护

**Rust+CUDA 本地 LLM 推理引擎，提供 OpenAI 兼容 API 与本地面板**

面向消费级 NVIDIA GPU（RTX 30xx/40xx/50xx）的本地 LLM 推理引擎，由 AOT 编译的 C++20/CUDA 内核、零依赖 Pure Rust 运行时与 NVRTC megakernel 组成。支持 LFM3/Qwen4-35B/Nanbeige 等模型的量化（W4A16/Q4_1/W2）、推测解码、chunked prefill、前缀缓存与 3 层 MoE VRAM/RAM/SSD 混合加载；提供 OpenAI /v1 HTTP/SSE 网关、/orchestrator、本地 dashboard 与 Tauri 桌面应用（在 ult-desktop 分支）。构建需要 CUDA 13.3 与 Windows 工具链；README 附多份审计文档与 112 条 Lean 定理的形式化验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI /v1 HTTP/SSE 兼容网关与本地 dashboard（127.0.0.1:8765）
- 3 层 VRAM/RAM/SSD 混合 MoE 引擎（Qwen4-35B-A3B）
- 推测解码、chunked prefill、前缀缓存与自定义量化位布局
- 112 条 Lean 4.34.1 形式化定理与多份 kernel/红队审计文档

## 适用场景

- 在 RTX 3060 等 12GB 消费级显卡上本地运行量化大模型
- 通过 OpenAI 兼容 /v1 API 把本地模型接入现有应用
- 管理 35B 级 MoE 模型的显存/内存/SSD 分层加载
- 本地部署 dashboard 与 /orchestrator 做推理管理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: ult — Fused NVRTC CUDA Kernels, Zero-Crate Rust Runtime & Audited Local Inference
> L51: ### 2. Localhost Dashboard, `/orchestrator` & OpenAI `/v1` Gateway (`ult-desktop` branch)
> L76: |**`GPU_PORTABILITY.md`**|RTX 30xx / 40xx / 50xx compatibility matrix and RTX-3060-specific defaults to tune on lar

## 星数曲线

```mermaid
xychart-beta
    title "Vaskrokodile/Ult 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 12 --> 22
    line [13, 15, 19, 21, 21]
```

2026-12-19 13 → 2026-12-26 21（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5d2bde992790` · [字段定义](../../DATASET.md)*
