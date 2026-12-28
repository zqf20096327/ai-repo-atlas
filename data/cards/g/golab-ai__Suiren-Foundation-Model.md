# golab-ai/Suiren-Foundation-Model

⭐ 19 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/golab-ai/Suiren-Foundation-Model) · 组织维护

**面向科研的分子基础模型库：预测量子性质与分子表示**

Suiren 分子基础模型的 API 与权重仓库，用于量子性质预测与分子表示学习。提供能量/力预测、等变原子级嵌入输出、自定义数据集微调与领域继续预训练（当前提供 Dimer 分子版本）。配置以 YAML 文件管理，通过 ModelLoader 类加载权重并执行推理，附带归一化常数与原子参考表。权重托管于 Hugging Face，Base 版本仅支持含 10 种元素的非周期性有机分子，逐分子推理以避免 OOM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 能量与力的量子性质预测及原子级等变嵌入
- 支持自定义数据集微调与领域继续预训练（CPT）
- YAML 配置管理，ModelLoader 类标准化加载与推理 API
- 三个权重版本：Suiren-Base、Suiren-Dimer、Suiren-ConfAvg

## 适用场景

- 预测有机分子的量子化学能量与力
- 提取原子级嵌入用于下游分子任务
- 在药物分子或电池分子领域做继续预训练
- 在自定义数据集上微调专用性质预测模型

## 场景标签

`科研工具` `微调` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L9: Suiren Molecular Foundation Model is designed for quantum property prediction and molecular representation learning.
> L13: - **Energy and Force Prediction**: Accurate quantum property prediction for molecular systems
> L171: **`inference(input_data: Data, denormalize_output: bool = False, atom_ref: bool = False) -> dict`**

## 星数曲线

```mermaid
xychart-beta
    title "golab-ai/Suiren-Foundation-Model 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-26", "2026-12-28"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-29 18 → 2026-12-28 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `16adefb759bf` · [字段定义](../../DATASET.md)*
