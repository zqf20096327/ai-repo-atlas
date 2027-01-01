# LAMDA-Tabular/TabKit

⭐ 72 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/LAMDA-Tabular/TabKit) · [官网](https://lamda-tabular.github.io/TabKit/) · 组织维护

**表格基础模型的 PyTorch 框架：统一预训练、微调与推理接口**

面向表格基础模型（TFM）的开源 PyTorch 框架，覆盖 31 个模型家族、37 个变体（含 TabPFN、TabICL 等 ICL 类模型），以 scikit-learn 风格接口提供分类与回归。将网络与预处理、集成、后处理分离，Trainer 支持从零预训练与检查点微调；提供注意力后端选择与 KV cache 量化（含 FP8 CUDA 内核）。面向 TFM 研究者与应用开发者，限制为需 Python 3.12+ 与 PyTorch 2.9+。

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

- 统一接口实现 37 个变体、31 个模型家族，通过 AutoModel.from_name 切换
- Trainer 支持从零预训练与在自有表格上微调检查点
- 预处理/后处理与网络分离，可跨模型家族复用同一策略
- 注意力后端与 KV cache 精度可独立配置（sdpa/fp8/int8 等）

## 适用场景

- 在同一评测协议下对比多个表格基础模型的预测性能与耗时
- 用标注行作为上下文对新表格做分类或回归预测
- 在自己的数据上微调或从零预训练表格基础模型
- 研究分布偏移下上下文选择策略对不同模型的影响

## 场景标签

`模型评测` `微调` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L23: **TabKit** is an open-source PyTorch framework for tabular foundation models, designed to advance TFM research and 
> L38: **Tabular foundation models (TFMs)** are neural networks pretrained on a wide range of tabular prediction tasks to 
> L40: **TabKit** implements each architecture as a PyTorch module and exposes it through a scikit-learn-style interface f

## 星数曲线

```mermaid
xychart-beta
    title "LAMDA-Tabular/TabKit 星数(近 12 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 77
    line [16, 32, 44, 55, 60, 61, 62, 61, 62, 69, 70, 72]
```

2026-12-19 16 → 2027-01-01 72（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `83f10758e920` · [字段定义](../../DATASET.md)*
