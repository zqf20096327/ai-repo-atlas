# zach0028/oxil

⭐ 382 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/zach0028/oxil) · [官网](https://oxil.dev) · 个人维护

**给 Mac 用户的 Apple Silicon 本地 LLM 推理引擎**

面向 Apple Silicon（M1–M6）Mac 的本地 LLM 推理引擎，以纯 Rust 实现并使用 Direct Metal 4 后端，支持 MLX safetensors、自有 FITQ/LDLQ 格式、FP8 safetensors 与零拷贝 GGUF v3 加载。针对长上下文编码 agent 场景提供 KV 缓存压缩、SSD 分层 MoE 卸载、MTP 投机解码、HotSessionPool 多 agent 批处理，并内置基于 Apple Neural Engine 的本地语音听写（14 种语言）。提供 OpenAI 兼容 API 服务器、CLI 与基准评测工具，需 Apple Silicon Mac 本机运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Direct Metal 4 通用引擎支持 MLX、FITQ、FP8 与零拷贝 GGUF v3（19 种 GGML 量化类型）
- HYPREX SSD 分层 MoE 卸载：95B MXFP4（57 GiB）可在 16.7 GiB RAM 中运行
- 内置 OXIL Voice：Cohere Transcribe 2.0 Nano 跑在 Apple Neural Engine 的本地听写，支持 14 种语言
- LoRA 适配器运行时加载（--adapter）与 oxil bench 基准评测/榜单提交

## 适用场景

- 在 64 GB MacBook 上本地运行长上下文编码 agent（OpenCode、Claude Code）
- 在小内存 Mac 上通过 SSD 卸载运行大参数量 MoE 模型
- 本地低延迟语音听写，与本地 LLM 同时运行且不占 GPU
- 用 oxil bench 提交自己的 Mac 基准结果到榜单

## 场景标签

`推理引擎` `模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: OXIL — Low-level LLM engine pushing Apple Silicon to its limits.
> L5:  Pure Rust + Direct Metal 4 · MLX, OXIL FITQ &amp; Zero-Copy GGUF v3.
> L33: > **Current scope (`v0.3.12` — OXIL Voice on Apple Neural Engine + Native Qwen 4 GGUF v3 + Gemma 4 + LoRA `oxil_zap

## 星数曲线

```mermaid
xychart-beta
    title "zach0028/oxil 星数(近 16 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 418
    line [14, 52, 57, 66, 73, 86, 127, 159, 172, 193, 275, 301, 320, 340, 366, 382]
```

2026-12-14 14 → 2026-12-31 382（+368）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f433bc4cc9f7` · [字段定义](../../DATASET.md)*
