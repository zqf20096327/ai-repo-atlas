# slwang-ustc/nano-vllm-v1

⭐ 109 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/slwang-ustc/nano-vllm-v1) · 个人维护 · 中文 README

**面向学习者掌握 vLLM V1 式调度的轻量 LLM 推理引擎**

基于 Nano-vLLM 的轻量 LLM 推理引擎，定位为学习型项目：在自动前缀缓存与 chunked prefill 基础上加入 vLLM V1 风格的 prefill/decode 混合调度、四种调度策略与请求级指标。支持分页 KV cache、FlashAttention、张量并行与 CUDA Graphs；基准测试可在 CPU 仿真（虚拟时钟，无 GPU 与权重）或真实 GPU 上运行，支持离线批量与在线到达回放两种模式。文档按请求流转、调度器、KV cache 等主题组织代码导读。运行需 Python 3.10–3.12，GPU 推理依赖 CUDA、NCCL 与 PyTorch 及本地 Qwen3 权重。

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

- 四种调度策略（static/adaptive/dynamic/both），可用 --ablation scheduling 在相同负载下对比
- CPU 仿真模式无需 GPU 与模型权重即可验证调度行为
- 离线批量与在线到达回放基准，输出延迟分位数、缓存命中率与吞吐
- 支持张量并行（示例中 Qwen3-14B 至 8 GPU）与 CUDA Graphs

## 适用场景

- 学习 LLM 推理引擎的调度与 KV cache 复用机制
- 在无 GPU 环境下仿真验证调度策略
- 复现与 Nano-vLLM 的对比基准并导出图表
- 对不同请求长度分布做调度参数扫描实验

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Nano-vLLM-v1 is a lightweight engine for learning how LLM inference works.
> L9: mixed prefill and decode, four scheduling policies and request-level metrics.
> L138: In a CUDA environment with NCCL and a compatible PyTorch build, run

## 星数曲线

```mermaid
xychart-beta
    title "slwang-ustc/nano-vllm-v1 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-20", "2026-12-30", "2026-12-31"]
    y-axis "stars" 105 --> 110
    line [106, 107, 108, 109, 109]
```

2026-12-02 106 → 2026-12-31 109（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `49590b854f8e` · [字段定义](../../DATASET.md)*
