# slwang-ustc/nano-vllm-v1

⭐ 108 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/slwang-ustc/nano-vllm-v1) · 个人维护 · 中文 README

**轻量 LLM 推理引擎：学习 vLLM V1 式调度与实验**

面向学习 LLM 推理机制的轻量引擎，基于 Nano-vLLM 的前缀缓存与 chunked prefill，加入 vLLM V1 式 prefill/decode 混合执行、四种调度策略与请求级指标。提供分页 KV cache、FlashAttention、张量并行、CUDA Graphs 等推理特性，离线与在线基准均支持 CPU 模拟（虚拟时钟，无需 GPU 与权重）和真实 GPU 推理，可做策略消融、参数扫描与中断续跑。定位为教学/实验工具而非生产服务。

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

- 四种调度策略（static/adaptive/dynamic/both）可在相同负载下消融对比
- CPU 模拟模式用虚拟时钟验证调度，无需 GPU 与模型权重
- 支持 paged KV cache、自动前缀缓存、FlashAttention、张量并行、CUDA Graphs
- 离线/在线基准输出延迟分位数、缓存命中率与吞吐指标

## 适用场景

- 无 GPU 环境下学习调度器行为并复现调度决策
- 对比不同 chunked prefill 与准入策略对吞吐延迟的影响
- 跟踪请求从排队到出 token 的完整引擎流程以理解推理引擎原理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Nano-vLLM-v1 is a lightweight engine for learning how LLM inference works.
> L10: Its offline and online benchmarks support CPU simulation and real
> L17: - **Scheduling** — continuous batching, chunked prefill and preemption with

## 星数曲线

```mermaid
xychart-beta
    title "slwang-ustc/nano-vllm-v1 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-12-03", "2026-12-20", "2026-12-21"]
    y-axis "stars" 104 --> 109
    line [105, 106, 107, 108, 108]
```

2026-11-22 105 → 2026-12-21 108（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f263640a1e7b` · [字段定义](../../DATASET.md)*
