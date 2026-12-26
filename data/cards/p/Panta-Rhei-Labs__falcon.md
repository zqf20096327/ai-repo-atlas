# Panta-Rhei-Labs/falcon

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Panta-Rhei-Labs/falcon) · 个人维护

**单 GPU 上运行 Gemma 4 E4B IT 的 Rust/CUDA 推理引擎**

Falcon 是面向单张 RTX 5060 Ti 的 Rust 与 CUDA 推理引擎，针对 Gemma 4 E4B IT 模型，以 BF16 贪心解码流式输出文本，上下文长度 2,048 token。核心机制包括分层 KV 缓存复用（前 24 层写入、后 18 层复用）与投机解码（草稿模型提议最多 10 个 token、主模型单次验证）。README 附带可复现的 llama.cpp 与 vLLM 对比基准（含 GSM8K 评分），推理二进制不依赖 Python。构建需 Linux、Rust、CUDA 13.1，默认目标 sm_120，权重与构建需约 20 GB 空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust + CUDA 实现的 Gemma 4 E4B IT 本地推理引擎
- 投机解码：草稿模型提议、主模型单次验证
- 分层 KV 缓存复用减少 prefill 开销
- 附带可复现的 llama.cpp/vLLM 对比基准与 GSM8K 评分

## 适用场景

- 在单张 RTX 5060 Ti 上本地运行 Gemma 4 E4B IT 生成文本
- 复现不同推理引擎在同一 GPU 上的性能对比
- 研究投机解码与 KV 缓存分层机制的 CUDA 实现

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: Falcon is a Rust and CUDA inference engine for Gemma 4 E4B IT on a single RTX 5060 Ti. It streams one greedy BF16 te
> L42: The first 24 layers write the KV cache. The last 18 reuse it, so only the final prompt row has to finish prefill. D
> L22: Each engine served the same 32 prompts in six orders on a 16 GB RTX 5060 Ti. Each warm request had 512 input and 12

## 星数曲线

```mermaid
xychart-beta
    title "Panta-Rhei-Labs/falcon 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-24 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `73cd2bf4d47c` · [字段定义](../../DATASET.md)*
