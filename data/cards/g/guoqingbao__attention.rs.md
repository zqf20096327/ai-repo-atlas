# guoqingbao/attention.rs

⭐ 32 · Cuda · MIT · 推送 2026-12-31 · [GitHub](https://github.com/guoqingbao/attention.rs) · 个人维护 · 中文 README

**为 Rust LLM 推理引擎提供 CUDA/Metal attention 算子库**

基于 Candle 构建的 Rust 算子库，为 LLM 推理提供底层 kernel：Flash-Attention-v2 风格 kernel（SM70–SM121）、Paged Attention、分块预填充、融合 MoE kernel、融合 RoPE、FP8 矩阵乘、Gated Delta Net/Mamba kernel 及 GPU 采样算子。支持多种 KV cache 量化格式（FP8、Turbo3/4/8）与 GGUF/ISQ 权重。通过 Cargo 依赖引入，以 feature flag（cuda/flash/metal/cutlass 等）启用各后端，供 xInfer (vLLM.rs) 与 candle-vllm 等推理引擎调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Flash-Attention-v2 风格 kernel，覆盖 SM70–SM121（V100 至 Blackwell）
- 多种 KV cache 量化格式（FP8、Turbo3/4/8）与 Split-K decode kernel
- 融合 MoE kernel 支持 prefill（WMMA）与 decoding（GEMV），含 FP8 权重
- Gated Delta Net kernel 与 MambaCache，支持 Qwen 3.5 线性注意力

## 适用场景

- 为 Rust 推理引擎（candle-vllm/xInfer）提供 attention 与 MoE 算子
- 在 NVIDIA GPU 或 Apple Silicon 上运行量化 KV cache 的长序列推理
- 在 Rust 项目中以 Cargo feature 按需启用 CUDA/Metal/CUTLASS 后端

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L7: `attention.rs` is a collection of high-performance CUDA and Metal kernels designed for Large Language Model (LLM) in
> L11: - ✅ **Native Flash Attention**: Flash-Attention-v2 style kernels supporting from SM70 to SM121 (V100 to Blackwell),
> L83: - `cuda`: Enable CUDA kernels and optimizations.

## 星数曲线

```mermaid
xychart-beta
    title "guoqingbao/attention.rs 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-12-04 32 → 2027-01-02 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7f6c63242f83` · [字段定义](../../DATASET.md)*
