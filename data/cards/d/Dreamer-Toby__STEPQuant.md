# Dreamer-Toby/STEPQuant

⭐ 105 · Python · 推送 2026-12-30 · [GitHub](https://github.com/Dreamer-Toby/STEPQuant) · [官网](https://arxiv.org/abs/2609.38169) · 组织维护 · 中文 README

**Delta-rule 循环状态量化的论文配套代码库**

ICLR 2027 论文 STEPQuant 的官方代码仓库，针对 Delta-rule 模型的持久循环状态做后训练量化：按误差生命周期分配比特（when）并按 key 行做双轴缩放拟合（where），校准一次后以打包状态内核与异步写回运行推理。仓库提供基于 SGLang 环境的校准、服务与评测脚本，可在 Qwen/Kimi 等模型上复现论文结果；示例需模型 checkpoint、CUDA 工具与四张 GPU。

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

- 生命周期感知比特分配与 key-row 感知双轴拟合两类量化机制
- 校准一次后打包状态内核与异步写回运行推理
- 提供复用 SGLang/评测/校准三个环境的脚本与评测套件
- 论文报告状态显存压缩 5 倍以上、总显存降低逾半

## 适用场景

- 复现论文中 Qwen/Kimi 模型的循环状态量化结果
- 在长生成任务上评估低比特状态量化的精度
- 在并发服务场景下压缩 Delta-rule 模型的状态显存

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L26: **STEPQuant** compresses the persistent recurrent states of Delta-rule models. It decides **when** errors will last
> L66: Run from the repository root. The tested stack uses **SGLang 0.5.12**, **PyTorch 2.11.0**, and **Triton 3.7.1**. Yo

## 星数曲线

```mermaid
xychart-beta
    title "Dreamer-Toby/STEPQuant 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-16", "2026-12-19", "2026-12-20", "2027-01-01"]
    y-axis "stars" 104 --> 114
    line [109, 111, 112, 113, 107, 108, 105, 105]
```

2026-12-03 109 → 2027-01-01 105（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `64312548de9e` · [字段定义](../../DATASET.md)*
