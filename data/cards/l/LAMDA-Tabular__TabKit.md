# LAMDA-Tabular/TabKit

⭐ 62 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/LAMDA-Tabular/TabKit) · [官网](https://lamda-tabular.github.io/TabKit/) · 组织维护 · 中文 README

**表格基础模型的定义、训练与推理框架**

开源 PyTorch 框架，统一定义、训练和运行表格基础模型（TFM），覆盖 31 个模型家族 37 个变体（含 TabPFN、TabICL、Kumo、Lattice 等）。每个架构实现为 PyTorch 模块，以 scikit-learn 风格接口提供分类与回归；通过 Trainer 支持从零预训练与微调，网络与预处理/集成/后处理解耦，可配置注意力后端与 KV cache 量化。需要 Python 3.12+ 与 PyTorch 2.9+。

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

- 31 个模型家族 37 个变体，AutoModel.from_name 一接口切换
- Trainer 支持从零预训练与检查点微调，训练配方可复用
- 注意力后端与 KV cache 量化（FP8/INT8）可独立配置
- 扩展覆盖 conformal prediction、可解释性、TabEBM 等

## 适用场景

- 在新表格数据上用 TabPFN/TabICL 等模型做分类与回归
- 在同一训练配方下对比开发新的表格模型架构
- 研究预处理/上下文选择策略在分布偏移下的跨模型表现

## 场景标签

`模型训练` `微调` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: **TabKit** is an open-source PyTorch framework for defining, training, and running tabular foundation models. It pr
> L37: **Tabular foundation models (TFMs)** are neural networks pretrained on a wide range of tabular prediction tasks to 
> L39: **TabKit** implements each architecture as a PyTorch module and exposes it through a scikit-learn-style interface f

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `233a7d0b4959` · [字段定义](../../DATASET.md)*
