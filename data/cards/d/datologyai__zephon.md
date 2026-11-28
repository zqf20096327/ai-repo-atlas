# datologyai/zephon

⭐ 95 · Python · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/datologyai/zephon) · [官网](https://zephon.io) · 组织维护

**为基础模型训练提供弹性确定性数据加载的 PyTorch 库**

Zephon 是 DatologyAI 开发的数据加载库，将训练内容的选择与数据加载/转换解耦，支持在线处理（tokenization、序列打包、过滤、动态混合）而无需昂贵的离线预处理。核心机制是弹性确定性：通过 lanes（canonical_replicas）划分数据，作业在被抢占后以不同 GPU 数量恢复时仍产出相同数据，并支持随模型 checkpoint 保存/恢复流水线状态。通过可选 extras 接入 S3/GCS/Azure 及多种分片格式，提供 TorchTitan 与 Megatron-LM 参考集成。当前为 beta 软件，Ray runner 为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 弹性确定性：改变数据并行度恢复训练后每个 global batch 数据不变
- 在线处理流水线：tokenization、序列打包、过滤、动态混合
- checkpoint 保存/恢复流水线位置，支持任意整除 lane 数的并行规模
- 可选 extras 按需接入云存储与 Parquet/HF/MDS/LitData/Lance 等分片格式

## 适用场景

- LLM/多模态训练中跨多种分片格式与云存储读取数据
- 作业被抢占后在更少 GPU 上恢复训练且数据序列不漂移
- 对比两个数据集的实验中保证除数据外其他条件不变
- 将数据流水线接入 TorchTitan 或 Megatron-LM 训练框架

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L21: Zephon is a high-performance data loading library that separates **what** you train on
> L6:  Fast, flexible, elastically deterministic data loading for foundation model training

## 星数曲线

```mermaid
xychart-beta
    title "datologyai/zephon 星数(近 11 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28"]
    y-axis "stars" 82 --> 96
    line [83, 84, 85, 83, 89, 90, 91, 93, 94, 95, 95]
```

2026-10-26 83 → 2026-11-28 95（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `447dacc3b477` · [字段定义](../../DATASET.md)*
