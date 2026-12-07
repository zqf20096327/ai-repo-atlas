# sangharshadhyeta/Strata-HotRod

⭐ 105 · C++ · MIT · 推送 2026-12-06 · [GitHub](https://github.com/sangharshadhyeta/Strata-HotRod) · [官网](https://sangharshadhyeta.github.io/Strata-HotRod/) · 个人维护

**在 RTX 3060 12GB 低内存 PC 上本地运行 125B Qwen MoE 模型的推理引擎分叉**

Strata 推理引擎的分叉，针对单张 RTX 3060（12 GB 显存）与 30 GB 内存的主机：将 Qwen3.8-Flash-Next（125B）的专家权重分置于 GPU、RAM 与 SSD 三层，配合预测式预取、驻留感知的专家替身与分页 K/V 流式读取，在 NVMe SSD 上流式读取超出内存的模型文件（78-111 GB），实测 50-70 tokens/s 与 262K 上下文。含 Strata 应用（Monitor/About 页面）、MTP 投机解码与会话缓存。仅在单一硬件与单一模型上验证，AMD/Windows/macOS 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级专家分层（GPU→RAM→SSD）加学习式 look-ahead 预取
- 驻留感知专家替身（router weight × logit gap ≤ budget）
- 262K 上下文的分页 K/V 流式与 45K 会话 0.4s 恢复
- 自带 Strata 应用：Monitor 专家热度图与逐层解码时间线

## 适用场景

- 在一块游戏显卡上本地运行 125B 级 MoE 模型，不上云
- 小内存主机通过 SSD 流式读取超大模型文件
- 长上下文（262K）本地对话与代码推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L50: A fork of Strata by Niko1221 and contributors (MIT). Strata keeps Qwen's experts in
> L90: **Yes.** On one RTX 3060 12 GB with 30 GB of RAM and an NVMe SSD, this fork runs Qwen3.8-Flash-Next (Qwen 3.8 Flash
> L166: The model has 512 experts per layer and picks 10 for every token; only some fit on the card. Everything this fork 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `25e47012ed99` · [字段定义](../../DATASET.md)*
