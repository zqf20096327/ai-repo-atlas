# slwang-ustc/nano-vllm-v1

⭐ 108 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/slwang-ustc/nano-vllm-v1) · 个人维护

**学习 LLM 推理调度的轻量引擎，实现 vLLM V1 风格调度**

基于 Nano-vLLM 构建的轻量推理引擎，定位为学习 LLM 推理机制的教学与实验工具：实现 vLLM V1 风格的 prefill/decode 混合调度、四种调度策略（static/adaptive/dynamic/both）、自适应批处理与动态 chunked prefill，并支持请求级指标。提供分页 KV cache、前缀缓存、FlashAttention、张量并行与 CUDA Graphs；基准测试支持 CPU 虚拟时钟仿真与真实 GPU 推理，可复现与 Nano-vLLM 的对比实验。文档含架构、调度器、KV cache 等引导式讲解。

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

- 四种调度策略可在相同负载下消融对比（--ablation scheduling）
- CPU 虚拟时钟仿真可在无 GPU 与模型权重下验证调度行为
- 离线与在线（Poisson 到达）基准，输出延迟分位数、缓存命中率与吞吐
- 提供离线与在线负载下与 Nano-vLLM 的配对对比复现流程

## 适用场景

- 在没有 GPU 的机器上用 CPU 仿真研究调度器行为
- 学习推理引擎中 KV cache 复用与 preemption 机制
- 复现 Nano-vLLM 与 V1 调度策略的延迟吞吐对比实验
- 按延迟目标扫描参数并比较四种调度策略

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Nano-vLLM-v1 is a lightweight engine for learning how LLM inference works.
> L17: - **Scheduling** — continuous batching, chunked prefill and preemption with
> L226: with scheduling ideas from vLLM.

## 星数曲线

```mermaid
xychart-beta
    title "slwang-ustc/nano-vllm-v1 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-03", "2026-12-20", "2026-12-25"]
    y-axis "stars" 104 --> 109
    line [105, 106, 107, 108, 108]
```

2026-11-26 105 → 2026-12-25 108（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d33efd5374c6` · [字段定义](../../DATASET.md)*
