# ZenCompute/ZenMargin

⭐ 3 · Cuda · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/ZenCompute/ZenMargin) · [官网](https://zencompute.github.io/ZenMargin/) · 组织维护

**Blackwell GPU 上的 4-bit 注意力内核与 KV cache，加速长上下文 LLM 推理**

面向 NVIDIA Blackwell GPU 的 NVFP4 注意力内核与 KV cache 库：每个 key/value 存为共享 scale 的双 limb NVFP4 记录，在线 margin gate 仅对 1–5% 关键块做 limb-2 精修，解码直接复用 prefill 写入的 4-bit 缓存。提供 drop-in Hugging Face 生成接口与独立 kernel API（pack/attend/decode），预编译二进制针对 Python 3.10 与特定 PyTorch/CUDA 组合，其他环境需从源码编译（CUDA 12.8+）。限制包括 head_dim=128、解码 GQA 比率限定为 {4,6,7,8}、仅 Linux x86-64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双 limb NVFP4 记录 + margin gate，无需 FP16 备份与重训练/校准
- 解码直接读取 prefill 写入的 4-bit 缓存，零 repacking
- 提供 Hugging Face transformers 集成与独立 kernel API
- 预编译 SM120 二进制，环境匹配时无需 CUDA 构建步骤

## 适用场景

- 在 RTX 50 系列 GPU 上加速长上下文 LLM 的 prefill 与解码
- 32GB 显存单卡运行 64K 上下文的 32 层模型服务
- 为 Hugging Face transformers 模型替换注意力实现以缩减 KV cache 占用

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: **A fast 4-bit (NVFP4) attention kernel and KV cache for long-context LLMs on NVIDIA Blackwell GPUs.**
> L17: - **Zero retraining, zero calibration:** Drop-in prefill, decoding, and Hugging Face generation APIs—the default va
> L53: - **GPU:** NVIDIA Blackwell with FP4 tensor-core support (compute capability 12.0, e.g., RTX 50 series / RTX PRO Bl

## 星数曲线

```mermaid
xychart-beta
    title "ZenCompute/ZenMargin 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b4e497c8d756` · [字段定义](../../DATASET.md)*
