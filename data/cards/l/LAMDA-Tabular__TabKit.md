# LAMDA-Tabular/TabKit

⭐ 72 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/LAMDA-Tabular/TabKit) · [官网](https://lamda-tabular.github.io/TabKit/) · 组织维护 · 中文 README

**表格基础模型的 PyTorch 统一框架：预训练、微调、推理、评测**

面向表格基础模型（TFM）研究的 PyTorch 框架，将 34 个模型家族的 41 个变体实现为 PyTorch 模块，并通过 scikit-learn 风格的统一接口（AutoModel.from_name、fit、predict）暴露分类与回归能力。聚焦 TabPFN、TabICL 等使用 in-context learning 的模型：给定标注行作支持集，对查询行预测而不更新权重。框架将网络与预处理、集成、后处理解耦，提供 Trainer 支持从头预训练与微调，可选注意力后端与 KV cache 量化（fp8/int8）。需要 Python 3.12+ 与 PyTorch 2.9+，首次使用自动下载权重。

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

- 34 个模型家族 41 个变体，通过 from_name 换名切换模型
- Trainer 支持从头预训练与在自有表格上微调
- 预处理/后处理以 ProcessingRecipe 解耦，可跨模型复用实验
- 可选注意力后端（sdpa/chunked_sdpa/fp8-Triton）与 KV cache 量化

## 适用场景

- 在新表格数据上用 TabPFN/TabICL 类模型做分类与回归预测
- 在统一训练配方下从头预训练或微调表格基础模型
- 同一评测协议下对比多个 TFM 的预测性能与推理时间
- 研究上下文选择策略在分布偏移下跨模型家族的表现

## 场景标签

`模型训练` `微调` `模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L23: **TabKit** is an open-source PyTorch framework for tabular foundation models, designed to advance TFM research and 
> L40: **Tabular foundation models (TFMs)** are neural networks pretrained on a wide range of tabular prediction tasks to 
> L42: **TabKit** implements each architecture as a PyTorch module and exposes it through a scikit-learn-style interface f

## 星数曲线

```mermaid
xychart-beta
    title "LAMDA-Tabular/TabKit 星数(近 13 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 77
    line [16, 32, 44, 55, 60, 61, 62, 61, 62, 69, 70, 72, 72]
```

2026-12-19 16 → 2027-01-02 72（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `32ef4d2f8280` · [字段定义](../../DATASET.md)*
