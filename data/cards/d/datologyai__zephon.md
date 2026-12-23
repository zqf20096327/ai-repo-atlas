# datologyai/zephon

⭐ 101 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/datologyai/zephon) · [官网](https://zephon.io) · 组织维护

**基础模型训练用的弹性确定性数据加载库**

Zephon 是 DatologyAI 开发的数据加载库，将“训练什么数据”与“数据如何加载变换”分离，支持在线处理（tokenization、序列打包、过滤、动态混合）替代离线预处理，并保证在并行度和硬件拓扑变化时输出确定性可复现。核心机制是 lanes（canonical_replicas）：数据划分为固定通道数，抢占后在任意整除的数据并行规模上恢复时每个 global batch 数据相同。通过 checkpoint/restore 与训练状态一起保存恢复位置，提供 TorchTitan 与 Megatron-LM 的参考集成。当前为 beta 软件，Ray runner 为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 弹性确定性：GPU 数量变化后恢复训练时每个 global batch 数据一致
- 在线处理支持 tokenization、序列打包、过滤与动态混合，替代离线预处理
- 按 optional extras 分发读取能力（S3/GCS/Azure、Hugging Face、Parquet、MDS、LitData、Lance 等）
- 提供 TorchTitan 与 Megatron-LM 两个训练框架的参考集成

## 适用场景

- 大模型预训练中数据集被抢占缩容后无缝恢复训练
- 对比两个数据集的实验中控制数据加载变量一致
- 多来源数据在线混合与打包训练流水线搭建

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L21: Zephon is a high-performance data loading library that separates **what** you train on
> L121: We maintain reference integrations for two training frameworks, each in its own fork with

## 星数曲线

```mermaid
xychart-beta
    title "datologyai/zephon 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 90 --> 102
    line [91, 93, 94, 95, 96, 97, 99, 100, 101, 101]
```

2026-11-24 91 → 2026-12-23 101（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `038e4455abb3` · [字段定义](../../DATASET.md)*
