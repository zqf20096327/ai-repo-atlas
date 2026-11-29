# PaddlePaddle/FlashMask

⭐ 67 · Python · BSD-3-Clause · 推送 2026-11-24 · [GitHub](https://github.com/PaddlePaddle/FlashMask) · 组织维护 · 中文 README

**面向长上下文训练的稀疏掩码高效注意力核库**

FlashMask 是一个支持灵活稀疏掩码的高效注意力核库，源自 PaddlePaddle/flash-attention，现独立维护。核心机制为列向稀疏掩码表示：将 2D 稠密掩码编码为每列行索引区间，内存复杂度从 O(N²) 降至 O(N)，并按掩码稀疏性跳过全遮蔽块的计算。核使用 CuTe DSL 在运行时 JIT 编译，实现 Hopper（SM90）与 Blackwell（SM100）的前向与反向，提供 PaddlePaddle 与 PyTorch 双前端接口；另含基于掩码的分布式注意力（通信/计算重叠与负载均衡，Overlap 仅支持 SM100）及大 head dim（512/512、576/512）支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 列向稀疏掩码表示，掩码内存复杂度 O(N²) 降至 O(N)
- CuTe DSL 运行时 JIT 编译的 SM90/SM100 前向与反向核
- 掩码感知分布式注意力：CPB 负载均衡与通信/计算 Overlap
- 大 head dim（512/512、576/512）支持独立与共享 KV 版本

## 适用场景

- 长上下文大模型训练中需要自定义稀疏注意力掩码
- 上下文并行（CP）训练中降低跨 GPU 通信与负载不均
- 需要大 head dim 或确定性注意力计算的训练任务

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L33: FlashMask is an **efficient attention kernel library** for flexible sparse masks. It uses a column-wise sparse mask
> L35: This repository evolved from PaddlePaddle/flash-attention and is now maintained as the standalone FlashMask reposit
> L51: FlashMask-4 provides three capabilities:

## 星数曲线

```mermaid
xychart-beta
    title "PaddlePaddle/FlashMask 星数(近 10 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-29"]
    y-axis "stars" 52 --> 68
    line [55, 56, 53, 60, 62, 63, 64, 66, 67, 67]
```

2026-10-27 55 → 2026-11-29 67（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `15c07a457175` · [字段定义](../../DATASET.md)*
