# slwang-ustc/nano-vllm-v1

⭐ 109 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/slwang-ustc/nano-vllm-v1) · 个人维护 · 中文 README

**轻量级 LLM 推理引擎，供学习 vLLM V1 式调度**

基于 Nano-vLLM 构建的轻量推理引擎，在自动前缀缓存与 chunked prefill 之上加入 vLLM V1 式 prefill/decode 混合执行、四种调度策略（static/adaptive/dynamic/both）与请求级指标。支持 CPU 仿真与真实 GPU 推理两种路径，提供离线与在线 benchmark、参数扫描与中断续跑，可复现与 Nano-vLLM 的单卡对比实验。面向学习 LLM 推理机制的开发者，附带架构、调度、KV cache 等文档指南。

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

- 四种调度策略可用 --ablation scheduling 在相同负载下对比
- CPU 仿真（虚拟时钟）无需 GPU 与模型权重即可验证调度逻辑
- 分页 KV cache、自动前缀缓存、FlashAttention、张量并行与 CUDA Graphs
- 离线与在线 benchmark 输出 TTFT/TPOT/ITL、缓存命中率与 goodput 统计

## 适用场景

- 学习 LLM 推理引擎的调度与 KV cache 复用机制
- 无 GPU 环境下仿真验证调度策略行为
- 复现与 Nano-vLLM 的吞吐与延迟对比实验
- 对 chunked prefill 与自适应批处理做参数扫描

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Nano-vLLM-v1 is a lightweight engine for learning how LLM inference works.
> L16:  tensor parallelism, selected `torch.compile` kernels and CUDA Graphs for eligible decode batches.
> L138: In a CUDA environment with NCCL and a compatible PyTorch build, run

## 星数曲线

```mermaid
xychart-beta
    title "slwang-ustc/nano-vllm-v1 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-20", "2026-12-30"]
    y-axis "stars" 105 --> 110
    line [106, 107, 108, 109]
```

2026-12-01 106 → 2026-12-30 109（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `80016a83acc7` · [字段定义](../../DATASET.md)*
