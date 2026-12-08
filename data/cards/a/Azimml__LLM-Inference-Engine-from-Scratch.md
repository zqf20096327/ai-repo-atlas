# Azimml/LLM-Inference-Engine-from-Scratch

⭐ 12 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/Azimml/LLM-Inference-Engine-from-Scratch) · 个人维护

**开发者用纯 PyTorch 实现的 LLM 推理引擎与 OpenAI 兼容服务**

名为 shrike 的 LLM 推理引擎，纯 PyTorch 从零实现，不依赖 vLLM 或自定义 CUDA，直接加载 Qwen2.5 safetensors 并提供 OpenAI 兼容的异步 HTTP API。实现 KV cache、Paged KV cache、continuous batching、chunked prefill、prefix caching 与 N-gram 投机解码，附 FastAPI/SSE 流式服务层。README 给出各机制的消融基准、负载测试及与 vLLM 同硬件对比数据；限制为单 GPU、bf16、无并行与量化。适合学习推理引擎内部机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Paged KV cache、continuous batching、chunked prefill、prefix caching、N-gram 投机解码的实现
- OpenAI 兼容 /v1/chat/completions 端点，SSE 流式，可用 openai 客户端直接指向
- 附各机制的消融基准、512 并发负载测试与 py-spy 火焰图
- Triton 分页注意力 decode kernel 为可选后端

## 适用场景

- 学习分页 KV cache 与 continuous batching 的工程实现
- 在单 GPU 上以 OpenAI 兼容接口本地服务 Qwen2.5 模型
- 复现推理技术的消融基准与负载测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: An LLM inference engine built from scratch in pure PyTorch — no vLLM, no
> L19: - **Async serving layer** — FastAPI + asyncio, SSE token streaming, OpenAI-compatible `/v1/chat/completions`, hundr
> L227: Requires Python ≥ 3.11. The default attention path is pure einsum and needs no

## 星数曲线

```mermaid
xychart-beta
    title "Azimml/LLM-Inference-Engine-from-Scratch 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-08"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-04 11 → 2026-12-08 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5c75988a7dba` · [字段定义](../../DATASET.md)*
