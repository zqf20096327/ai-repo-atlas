# ken2425pm/mi-scream

⭐ 13 · Cuda · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ken2425pm/mi-scream) · 个人维护

**在 AMD MI-25/MI-50 旧卡上运行 MoE 大模型的双卡分片推理引擎**

Scream-P100 双卡分片引擎的 HIP 移植：每层拆分到两张卡、专家权重驻留 HBM、跨卡求和经 pinned host memory 完成，使 2017 年的 AMD 服务器卡能运行 Qwen4-35B-A3B 与 Flash-Next 177B。README 给出 2x MI-25 的吞吐与功耗实测数据、GSM8K/MMLU 正确性对照（与 llama.cpp 同卡同量化对比），并附内核耗时分析。gfx900 路径已验证，gfx906 为计划目标；每几何参数对应一个二进制，需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双卡分片 MoE 引擎：层拆分+专家驻留 HBM+pinned host 内存求和
- 2x MI-25 实测 Qwen4-35B-A3B decode 79.3 tok/s @ 125 W
- 基于 500 题 GSM8K 与 MMLU 数据集的正确性对照与内核耗时剖析
- AMD 相关改动隔离于 FNX_HIP，上游 CUDA/P100 构建保持不变

## 适用场景

- 手头有 MI-25/MI-50 旧卡想本地跑 MoE 大模型
- 对旧代 AMD 卡上的推理吞吐与功耗做调优实验
- 需要与 llama.cpp 同条件对照验证模型输出正确性

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Scream's split MoE engine for AMD Radeon Instinct MI-25 (gfx900) and MI-50 (gfx906).**
> L5: A HIP port of Scream-P100's two-card split engine: every layer split
> L6: across two cards, the experts resident in HBM, the cards' sums meeting in pinned host memory. It runs

## 星数曲线

```mermaid
xychart-beta
    title "ken2425pm/mi-scream 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-16", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 4 --> 14
    line [5, 7, 8, 9, 10, 12, 13, 13]
```

2026-12-10 5 → 2026-12-29 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `623b9bafc117` · [字段定义](../../DATASET.md)*
