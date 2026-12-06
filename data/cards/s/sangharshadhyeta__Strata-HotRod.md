# sangharshadhyeta/Strata-HotRod

⭐ 105 · C++ · MIT · 推送 2026-12-05 · [GitHub](https://github.com/sangharshadhyeta/Strata-HotRod) · [官网](https://sangharshadhyeta.github.io/Strata-HotRod/) · 个人维护

**让 125B MoE 模型在 RTX 3060 12GB/30GB 内存本地运行的推理引擎分叉**

Strata 推理引擎的分叉（MIT），面向在自己硬件上搭建本地 LLM 的玩家与调优者。核心机制是把 MoE 专家按热度分三层放置——显卡、RAM、SSD——并用可学习的预取器预测后续层所需专家、提前从 SSD 读取，配合替身专家替换与草稿头投机解码，使 78GB IQ3_S 量化的 Qwen3.8-Flash-Next 在 30GB 内存下以 50-70 tokens/s 运行（262K 上下文）。全流程本地运行，仅首次从 Hugging Face 下载模型；README 声明结果来自单机单模型测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 三级专家放置：显卡 → RAM → SSD，可学习预取从 SSD 提前读取专家
- 替身专家替换机制及可选的翻转复查（STRATA_FRAGILE_RECHECK）
- 草稿头投机解码与在线自调优（校准、预算自测）
- 另一分支支持 341GB DeepSeek-V4.1-Flash（5-10 tokens/s）

## 适用场景

- 在一张 RTX 3060 上本地运行超显存容量的 125B MoE 模型
- 低内存 PC 上离线跑大上下文（131K-262K）对话
- 围绕 SSD 流式读取路径调优和实验推理引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18:  A 125-billion-parameter AI on one gaming card, streaming from your SSD.
> L45: A fork of Strata by Niko1221 and contributors (MIT). Strata keeps Qwen's experts in
> L68: **Does it need a cloud service?** No. Everything runs on your PC. Setup downloads the model once from Hugging Face.

## 星数曲线

```mermaid
xychart-beta
    title "sangharshadhyeta/Strata-HotRod 星数(近 16 点)"
    x-axis ["2026-11-08", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 4 --> 114
    line [13, 14, 38, 61, 68, 74, 83, 87, 91, 96, 97, 99, 100, 101, 103, 105]
```

2026-11-08 13 → 2026-12-06 105（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `b031698bef82` · [字段定义](../../DATASET.md)*
