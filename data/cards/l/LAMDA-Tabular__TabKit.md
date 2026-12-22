# LAMDA-Tabular/TabKit

⭐ 55 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/LAMDA-Tabular/TabKit) · [官网](https://lamda-tabular.github.io/TabKit/) · 组织维护

**表格基础模型的 PyTorch 统一框架：训练与推理一个接口**

面向表格基础模型（TFM）的开源 PyTorch 框架，覆盖 30 个模型家族、36 个变体（含 TabPFN、TabICL、Kumo、Lattice），以 scikit-learn 风格接口提供分类与回归预测。核心机制：将网络与预处理/集成/后处理分离，Trainer 支持从零预训练与微调检查点，注意力后端与 KV cache 量化可独立配置；提供共形预测、可解释性、无监督学习、合成数据等扩展。要求 Python 3.12+ 与 PyTorch 2.9+，从 PyPI 安装。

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
- Trainer 支持从零预训练与微调，可用在线先验生成训练任务
- 注意力后端与 KV cache 量化（fp8/int8）可独立配置
- 扩展覆盖共形预测、Shapley 可解释性、TabEBM 合成数据、多输出预测

## 适用场景

- 在同一接口下比较不同表格基础模型在分类/回归任务上的表现
- 在自己的表格数据上预训练或微调 TFM 检查点
- 研究分布偏移下上下文选择策略在不同模型家族间的效果
- 对表格预测结果做共形校准或 Shapley 归因分析

## 场景标签

`微调` `模型训练` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: **TabKit** is an open-source PyTorch framework for defining, training, and running tabular foundation models. It pr
> L33: **Tabular foundation models (TFMs)** are neural networks pretrained on a wide range of tabular prediction tasks to 
> L35: **TabKit** implements each architecture as a PyTorch module and exposes it through a scikit-learn-style interface f

## 星数曲线

```mermaid
xychart-beta
    title "LAMDA-Tabular/TabKit 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 13 --> 58
    line [16, 32, 44, 55]
```

2026-12-19 16 → 2026-12-22 55（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3d4f25fcef46` · [字段定义](../../DATASET.md)*
