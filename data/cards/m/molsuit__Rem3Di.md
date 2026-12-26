# molsuit/Rem3Di

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/molsuit/Rem3Di) · [官网](https://arxiv.org/abs/2607.19977) · 组织维护

**面向科研人员的 3D 分子表示学习库**

Rem3Di 从等变原子基础模型（MACE）学习平滑、含手性的 3D 分子表示与描述符。提供数据集准备（prepare/select 脚本、统一 dataset.yaml/parquet/atp 格式）、预训练（支持 Slurm 提交至 H200/B200 或本地运行）、基准评估与描述符空间分析流程。以 Python 包发布，要求 Python >=3.12，文档站含安装、快速入门、下游训练等章节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从等变原子基础模型学习平滑、含手性的 3D 分子表示
- 统一数据集格式（memory-mapped structures.atp，微秒级单结构读取）
- 提供预训练、下游 head 训练与描述符空间分析完整流程
- 可选 cuEquivariance GPU 内核与 W&B 训练日志

## 适用场景

- 为量子化学/材料科学基准生成分子描述符
- 在自有语料上预训练 3D 分子表示模型
- 在预训练 checkpoint 上运行基准评估与化学空间导出

## 场景标签

`科研工具` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L3:  Learning smooth, chiral 3D molecular representations from equivariant atomistic foundation models
> L28: uv pip install remedi                     # PyTorch + MACE, descriptors on CPU or GPU
> L72: 2. Submit it to DAIS: `uv run python scripts/submit_job.py <training_config.yaml> --time 06:00:00`. Each config is 

## 星数曲线

```mermaid
xychart-beta
    title "molsuit/Rem3Di 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-27 20 → 2026-12-26 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `10e8da13917f` · [字段定义](../../DATASET.md)*
