# Clare-Nie/MemOnce

⭐ 46 · Python · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/Clare-Nie/MemOnce) · [官网](https://clare-nie.github.io/MemOnce/) · 个人维护

**面向研究者的长上下文 LLM 记忆架构实现与训练/推理代码**

论文《MemOnce》的官方实现：一种面向长程持续语言建模的记忆架构，核心机制为仅缓存一份压缩的全局记忆并在输入时检索一次——记忆编码-解码器只保留末层隐状态的 1/r 子集并按需解码为各层 KV 缓存，记忆稀疏注意力共享路由索引以保持活跃 GPU 状态恒定。代码提供从零预训练（158M–945M）、基于冻结 Qwen3.5-2B/4B 骨干的后训练适配，以及长上下文基准评测脚本。检查点 264 MB 需搭配 Qwen3.5-4B 基座模型下载运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次缓存+单次检索的全局记忆机制，活跃 GPU 缓存保持常量、持久库可扩展至 CPU/SSD
- 提供从零预训练（158M–945M）与 Qwen3.5 骨干后训练两条路径
- 支持 6 个长上下文基准（membench/locomo/longmemeval 等）评测脚本
- 记忆索引描述子可零样本迁移至检索与上下文重排序任务

## 适用场景

- 复现论文中的长上下文记忆实验与基准评测
- 在超长文档场景下基于 Qwen3.5 骨干做后训练适配
- 研究 KV 缓存压缩与稀疏记忆检索机制

## 场景标签

`模型评测` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L11: **MemOnce** is a foundation architecture designed for long-horizon continual language modeling.
> L36: - **Memory Encoder-Decoder:** Caches only a trailing `1/r` subset of final-layer hidden states as compact memory an
> L155: │   ├── memonce.py                   #   Self-contained model (torch + fla)

## 星数曲线

```mermaid
xychart-beta
    title "Clare-Nie/MemOnce 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 7 --> 49
    line [10, 19, 29, 31, 38, 40, 41, 42, 43, 44, 45, 46, 46]
```

2026-11-24 10 → 2026-12-23 46（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `de2baff337d5` · [字段定义](../../DATASET.md)*
