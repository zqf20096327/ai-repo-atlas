# LAMDA-Tabular/TabKit

⭐ 44 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/LAMDA-Tabular/TabKit) · [官网](https://lamda-tabular.github.io/TabKit/) · 组织维护 · 中文 README

**表格基础模型的 PyTorch 定义与训练推理框架**

TabKit 是一个开源 PyTorch 框架，用于定义、训练和运行表格基础模型（TFM），内置 30 个模型家族、36 个变体的 PyTorch 实现（含 TabPFN、TabICL、Kumo、Lattice 等），通过 scikit-learn 风格接口提供分类与回归。框架将网络与预处理、集成、后处理分离，支持从零预训练与检查点微调（Trainer）、可切换的注意力后端与 KV cache 量化，并提供共形预测、可解释性、无监督学习等扩展。要求 Python 3.12+ 和 PyTorch 2.9+，以包名 tfmkit 发布于 PyPI。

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

- 30 个模型家族、36 个变体的原生 PyTorch 实现，统一 AutoModel 接口
- Trainer 支持从零预训练与微调预训练模型，CPU 可跑基础示例
- 注意力后端与 KV cache 精度可独立配置（SDPA/FP8/INT8 等）
- 扩展覆盖共形预测、Shapley 可解释性、TabEBM 合成数据生成等

## 适用场景

- 在统一接口下对比和评估多个表格基础模型家族
- 用自己的表格数据预训练或微调表格基础模型
- 对表格分类/回归任务做 ICL 预测而不更新权重
- 做特征消融、分布偏移下的上下文选择策略实验

## 场景标签

`微调` `模型训练` `推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: **TabKit** is an open-source PyTorch framework for defining, training, and running tabular foundation models. It pr
> L33: **Tabular foundation models (TFMs)** are neural networks pretrained on a wide range of tabular prediction tasks to 
> L35: **TabKit** implements each architecture as a PyTorch module and exposes it through a scikit-learn-style interface f

## 星数曲线

```mermaid
xychart-beta
    title "LAMDA-Tabular/TabKit 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 14 --> 46
    line [16, 32, 44]
```

2026-12-19 16 → 2026-12-21 44（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d1bedbfcd922` · [字段定义](../../DATASET.md)*
