# microsoft/kascade

⭐ 10 · Python · MIT · 推送 2026-07-02 · [GitHub](https://github.com/microsoft/kascade) · [官网](https://arxiv.org/abs/2512.16391) · 组织维护

**长上下文 LLM 推理的无训练稀疏注意力加速方法**

Kascade 是一种 training-free 的稀疏注意力方法，针对长上下文 LLM 推理中注意力带来的延迟：在少量 anchor 层用动态规划选取并计算精确 Top-k 索引，在中间 reuse 层复用这些索引，选取按 head 区分，覆盖 prefill 与 decode。论文报告在 H100 上 decode 注意力相对 FlashAttention-3 基线最高 4.1 倍加速、prefill 2.2 倍，并在 LongBench、AIME-24 上给出精度对比脚本。提供评估脚本、复现论文图表的命令、Python API，vllm 集成代码位于独立分支且标注为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- anchor 层动态规划选层 + reuse 层索引复用的稀疏注意力机制
- head-aware 的 Top-k 选择与复用
- 提供 LongBench / AIME-24 评估与论文图表复现脚本
- 支持 accelerate launch 多 GPU DDP 运行评估

## 适用场景

- 对长上下文推理模型做注意力加速实验
- 复现论文中的性能与精度对比结果
- 在自己的模型上选取 anchor 层并生成 head mapping

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Attention is the dominant source of latency during long-context LLM inference, an increasingly popular workload with
> L11: **The vllm code and paged kernels are currently in the vllm_integration branch. The code is experimental and subjec
> L56: Below is the template for running evaluation on one of the supported datasets using a given model and a set of stra

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/kascade 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-04 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `8e6d1ce3826e` · [字段定义](../../DATASET.md)*
