# GuyOnWifi/vllm-ladder

⭐ 179 · Python · 推送 2026-11-23 · [GitHub](https://github.com/GuyOnWifi/vllm-ladder) · [官网](https://easonhuang.dev/blog/llm_inference_engine) · 个人维护

**逐步构建的教学型 LLM 推理引擎（Qwen3-0.6B）**

针对 Qwen3-0.6B 从零实现的 LLM 推理引擎，按 git tag 组织为 10 个递进步骤（rung）：从基础实现开始，依次加入静态批处理、KV 缓存、连续批处理、chunked prefill、FlashAttention、分页 KV 缓存、前缀缓存、CUDA graphs 与重叠调度。README 提供 TTFT/TPOT/ITL/E2E 等延迟指标与三类基准（serve/latency/throughput）在 RTX 3060 12GB 上的逐级数据，读者可逐步 diff 查看每步优化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个递进 git tag，每步可浏览或 diff 对应代码
- 逐级基准数据：TTFT/TPOT/ITL/E2E 的 p50/p90/p99
- 实现 KV cache、continuous batching、paged attention、CUDA graphs、overlap scheduling 等机制
- 与 HuggingFace 实现做正确性对照

## 适用场景

- 逐阶段学习 LLM 推理优化的实现细节
- 在自己的 GPU 上复现 serve/latency/throughput 三类基准
- 对比不同优化手段对延迟各分位数的影响

## 场景标签

`推理引擎` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: An LLM inference engine for Qwen3-0.6B, built from scratch one optimization at a time.
> L7: Each rung is a git tag, so you can browse the code at any step or diff it against the previous one:

## 星数曲线

```mermaid
xychart-beta
    title "GuyOnWifi/vllm-ladder 星数(近 16 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 120 --> 184
    line [125, 130, 151, 159, 162, 164, 166, 167, 170, 172, 173, 176, 177, 178, 179, 179]
```

2026-12-06 125 → 2026-12-26 179（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1518381592a4` · [字段定义](../../DATASET.md)*
