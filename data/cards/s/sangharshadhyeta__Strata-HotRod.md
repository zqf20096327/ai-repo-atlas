# sangharshadhyeta/Strata-HotRod

⭐ 115 · C++ · MIT · 推送 2026-12-15 · [GitHub](https://github.com/sangharshadhyeta/Strata-HotRod) · [官网](https://sangharshadhyeta.github.io/Strata-HotRod/) · 个人维护

**在 RTX 3060 12GB 上本地运行 125B MoE 模型的推理引擎分支**

Strata 的分支：通过三级存储（显存→内存→SSD）专家分层、驻留感知的替身专家替换与可学习的 look-ahead 预取，在 30 GB RAM、12 GB VRAM 的单卡上以 50-70 tok/s 运行 78 GB 量化版 Qwen3.8-Flash-Next（125B），支持 262K 上下文、MTP 投机解码与对话缓存。完全本地运行，模型一次性从 Hugging Face 下载。仅在单台 NVIDIA 机器上测试过，仅支持 Qwen 主分支；DeepSeek 模型在另一分支。提供 setup.sh 与 Strata 图形界面（监控页、About 页）。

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

- 卡/RAM/SSD 三级专家分层，SSD 流式读取超出内存的模型权重
- STAND-INS 驻留感知专家替换与 LOOK-AHEAD 学习式预取
- 262K 上下文分页 K/V 流式与 45K 对话 0.4 s 恢复
- MTP 投机解码、可选视觉输入与 Monitor/About 图形页面

## 适用场景

- 在单张 12 GB 游戏显卡上本地运行 125B 参数大模型
- 低内存 PC 上推理超出 RAM 容量的量化 MoE 模型
- 离线环境下运行长上下文（262K）本地 LLM

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L24:  A 125-billion-parameter AI on one gaming card, streaming from your SSD.
> L35:  GPU: RTX 3060 12 GB
> L52: A fork of Strata by Niko1221 and contributors (MIT). Strata keeps Qwen's experts in

## 星数曲线

```mermaid
xychart-beta
    title "sangharshadhyeta/Strata-HotRod 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 4 --> 125
    line [14, 38, 61, 68, 74, 83, 87, 91, 96, 97, 99, 100, 101, 103, 105, 106, 109, 111, 113, 114, 115]
```

2026-11-18 14 → 2026-12-17 115（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `bf2271a9e677` · [字段定义](../../DATASET.md)*
