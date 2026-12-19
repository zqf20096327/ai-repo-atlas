# kaze985/qwen4-35b-strata-tuning

⭐ 3 · 推送 2026-12-19 · [GitHub](https://github.com/kaze985/qwen4-35b-strata-tuning) · 个人维护

**在 16GB AMD 显卡上调优 Qwen4-35B 的实测笔记**

一篇技术调优记录：在 RX 9070 XT (16 GB) 上用 Strata 引擎 HIP 后端运行 Qwen4-35B-A3B MoE 模型，记录达到的解码速度、上下文与视觉输入配置。核心内容包括：按自有流量训练专家路由 profile、从 shard 1 提取 MTP 草稿块、通过 STRATA_ARENA_PIN_GIB 修复 pinned 内存崩溃、RAM expert arena 大小对速度的决定性影响，以及量化等级与 MTP 草稿头的对比测量。提供 GGUF 拆分与 profile 生成的 Python 脚本命令，全部数据来自单机实测。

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

- 流量 trace 训练专家 profile 使 SSD expert 读取从 49.7 GB 降至 16.6 GB
- STRATA_ARENA_PIN_GIB 环境变量修复启动时 pinned 内存耗尽崩溃
- RAM expert arena 大小（10.5 vs 6.4 GiB）决定 194 vs 68 tok/s
- 三种 MTP 草稿头在同一语料上的接受率对比

## 适用场景

- 在 16GB 显存的 RDNA4 显卡上本地运行 35B MoE 模型
- 排查 Strata 引擎启动崩溃与速度回退问题
- 为本地流量特征定制 MoE 专家路由 profile

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # Qwen4-35B-A3B on a 16 GB Radeon: Strata tuning notes
> L7: Everything below is measured on one machine, not extrapolated. Where a number came from a
> L33: |Engine|Strata 0.1.75.1, prebuilt Windows HIP package (archs gfx1200/gfx1201)|

## 星数曲线

```mermaid
xychart-beta
    title "kaze985/qwen4-35b-strata-tuning 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9bbf3356a89e` · [字段定义](../../DATASET.md)*
