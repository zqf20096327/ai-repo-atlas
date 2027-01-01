# ken2425pm/mi-scream

⭐ 13 · Cuda · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ken2425pm/mi-scream) · 个人维护

**在 AMD MI-25/MI-50 老卡上双卡分片运行 MoE 大模型的推理引擎**

Scream-P100 双卡分片引擎向 AMD Instinct MI-25 (gfx900) 的 HIP 移植版：每层拆分到两张卡、专家权重驻留 HBM、跨卡求和经 pinned 主存完成。当前在 2× MI-25 16 GB 上以 125/150 W 功耗墙运行 Qwen4-35B-A3B 与 Qwen3.8 Flash-Next 177B 两个模型（27B 几何未支持），附带完整的 prefill 测量协议、GSM8K/MMLU 正确性评分和内核级性能剖析文档。状态标注为实验性，仅在一台机器上验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 双卡分片 MoE：每层跨两张卡、专家驻留 HBM、pinned 主存汇合
- 仅支持两个模型：Qwen4-35B-A3B（Q35=1）与 Flash-Next（Q35=0）
- 附 NIAH 标准 prompt 的 prefill 测量协议与 125 W 阶梯数据（4k–524k）
- 以数据集 key 全量 500 题 GSM8K/MMLU 评分并与 llama.cpp 对照

## 适用场景

- 在二手 MI-25/MI-50 服务器卡上本地运行 35B 级 MoE 模型
- 对 ROCm 官方支持边缘化的 gfx900/gfx906 卡做 LLM 推理
- 在受限功耗墙下复现并核对引擎的吞吐与正确性基准

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Scream's split MoE engine for AMD Radeon Instinct MI-25 (gfx900) and MI-50 (gfx906).**
> L6: across two cards, the experts resident in HBM, the cards' sums meeting in pinned host memory. It runs
> L79: - **gfx900 (MI-25): verified.** Two MI-25 16 GB, TheRock ROCm 10.3, on PER720.

## 星数曲线

```mermaid
xychart-beta
    title "ken2425pm/mi-scream 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-16", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2027-01-01"]
    y-axis "stars" 4 --> 14
    line [5, 7, 8, 9, 10, 12, 13, 13]
```

2026-12-10 5 → 2027-01-01 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7f20915c4e5b` · [字段定义](../../DATASET.md)*
