# Dreamer-Toby/STEPQuant

⭐ 108 · Python · 推送 2026-12-17 · [GitHub](https://github.com/Dreamer-Toby/STEPQuant) · [官网](https://arxiv.org/abs/2609.38169) · 组织维护

**Delta-rule 模型循环状态量化的论文代码库（ICLR 2027）**

ICLR 2027 论文 STEPQuant 的官方代码仓库，研究 Delta-rule 模型循环状态的训练后量化。方法按误差寿命与关键行做逐位分配，固定分配一次校准，配合打包状态内核与异步写回做推理。仓库提供校准、SGLang 服务与评测脚本，支持 Qwen 与 Kimi-Linear 检查点，测试栈为 SGLang 0.5.12 / PyTorch 2.11.0 / Triton 3.7.1，示例需要 CUDA 与四块 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 寿命感知逐位分配 + key 行感知双轴拟合的量化方法
- 论文报告循环状态内存压缩 5.03×/5.08×，总内存降低 68.7%/53.7%
- 提供校准、服务与评测套件的复现脚本
- 论文发表于 ICLR 2027 并提供 arXiv 与 OpenReview 链接

## 适用场景

- 复现论文中 Qwen/Kimi 模型状态量化的实验结果
- 对 Delta-rule 模型进行低比特状态量化校准
- 在长生成任务上评测量化后模型的精度与吞吐

## 场景标签

`模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  ICLR 2027 paper on OpenReview
> L9: Welcome to the official code repository for **STEPQuant: When and Where Errors Matter in Delta-Rule Recurrent State 
> L26: **STEPQuant** compresses the persistent recurrent states of Delta-rule models. It decides **when** errors will last

## 星数曲线

```mermaid
xychart-beta
    title "Dreamer-Toby/STEPQuant 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-16", "2026-12-18"]
    y-axis "stars" 103 --> 114
    line [104, 105, 106, 107, 109, 111, 112, 113, 107, 107]
```

2026-11-19 104 → 2026-12-18 107（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d55254f5977e` · [字段定义](../../DATASET.md)*
