# sangharshadhyeta/Strata-HotRod

⭐ 105 · C++ · MIT · 推送 2026-12-06 · [GitHub](https://github.com/sangharshadhyeta/Strata-HotRod) · [官网](https://sangharshadhyeta.github.io/Strata-HotRod/) · 个人维护

**在 RTX 3060 12GB 上本地运行 125B Qwen MoE 模型的 Strata 分支**

Strata 的分支，面向在低配硬件上自托管大模型的用户：将 Qwen3.8-Flash-Next（125B，MoE）的专家按热度分布在 GPU、RAM 与 NVMe SSD 三个层级，RAM 不足的专家从 SSD 流式读取，并用可学习的预取器提前猜测所需专家。在 RTX 3060 12 GB + 30 GB RAM 的单机上，78 GB IQ3_S 量化以 50-70 tokens/s 运行（131K 上下文，最长支持 262K）。自带 chat 界面与 Monitor 监控面板，MIT 许可，数据不出本机，模型从 Hugging Face 下载。仅在单一 NVIDIA 卡上测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层专家分级：GPU→RAM→SSD，SSD 流式读取
- 可学习的 look-ahead 预取器（在本地训练，提供已训练权重）
- stand-in expert 替换与可选 flip re-check 复核机制
- 自带 chat 界面与 Monitor（速度、显存、命中率监控）

## 适用场景

- 在一张 12 GB 游戏卡上加 30 GB 内存本地跑 125B MoE 模型
- 不想上云、要求推理数据不出本机
- 长上下文（131K-262K）本地对话与代码问答

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L49: A fork of Strata by Niko1221 and contributors (MIT). Strata keeps Qwen's experts in
> L64: **Yes.** On one RTX 3060 12 GB with 30 GB of RAM and an NVMe SSD, this fork runs Qwen3.8-Flash-Next (Qwen 3.8 Flash
> L153: **Three tiers: card → RAM → SSD.** The hottest experts on the card, the next in a RAM tier sized from free memory,

## 星数曲线

```mermaid
xychart-beta
    title "sangharshadhyeta/Strata-HotRod 星数(近 17 点)"
    x-axis ["2026-11-08", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 4 --> 114
    line [13, 14, 38, 61, 68, 74, 83, 87, 91, 96, 97, 99, 100, 101, 103, 105, 105]
```

2026-11-08 13 → 2026-12-07 105（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8c47ab7ad0ac` · [字段定义](../../DATASET.md)*
