# LAMDA-Tabular/TabKit

⭐ 62 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/LAMDA-Tabular/TabKit) · [官网](https://lamda-tabular.github.io/TabKit/) · 组织维护

**表格基础模型的 PyTorch 统一框架：预训练到推理**

TabKit 是定义、训练与运行表格基础模型（TFM）的 PyTorch 框架，收录 31 个模型家族 37 个变体（如 TabPFN、TabICL、Kumo、Lattice），通过 scikit-learn 风格的 fit/predict 接口完成分类与回归。它将网络与预处理、集成、后处理解耦，Trainer 支持从零预训练与微调，并提供共形预测、Shapley 解释、无监督学习和 TabEBM 合成数据等扩展。基准部分在 TabArena-Lite 上与 15 个模型的上游实现对比耗时与 Elo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 31 个模型家族 37 个变体，统一 AutoModel.from_name 接口切换
- Trainer 支持从零预训练与预训练模型微调
- 预处理/后处理以 ProcessingRecipe 形式可替换并跨模型复用
- 注意力后端与 KV cache 量化（fp8/int8）可独立配置

## 适用场景

- 在新表格数据上用 ICL 模型做分类与回归预测
- 以统一训练配方开发与对比新的表格模型架构
- 跨模型家族研究上下文选择与预处理策略
- 对表格数据做缺失值填补、异常检测与合成样本生成

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L22: **TabKit** is an open-source PyTorch framework for defining, training, and running tabular foundation models. It pr
> L38: **TabKit** implements each architecture as a PyTorch module and exposes it through a scikit-learn-style interface f
> L90: Use `Trainer` to pretrain a model from scratch or fine-tune a checkpoint on your own tables. Choose the architectur

## 星数曲线

```mermaid
xychart-beta
    title "LAMDA-Tabular/TabKit 星数(近 8 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 12 --> 66
    line [16, 32, 44, 55, 60, 61, 62, 62]
```

2026-12-19 16 → 2026-12-26 62（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8c3cd73dbca7` · [字段定义](../../DATASET.md)*
