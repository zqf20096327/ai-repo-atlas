# LAMDA-Tabular/TabKit

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/LAMDA-Tabular/TabKit) · [官网](https://lamda-tabular.github.io/TabKit/) · 组织维护

**表格基础模型的 PyTorch 定义框架：统一训练与推理接口**

面向表格基础模型（TFM）的开源 PyTorch 框架，内置 30 个模型家族、36 个变体（含 TabPFN、TabICL、Kumo、Lattice 等）的原生实现，通过 scikit-learn 风格接口执行分类与回归，支持 in-context learning（用带标签行作上下文、不更新权重地预测）。Trainer 支持从头预训练与检查点微调；网络与预处理/集成/后处理解耦；可独立配置注意力后端与 KV cache 量化。要求 Python 3.12+、PyTorch 2.9+；权重按各发布方条款单独分发。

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

- 30 个模型家族 36 个变体的统一 PyTorch 实现与 AutoModel.from_name 接口
- Trainer 支持从头预训练与微调，可复用数据生成器与基准协议
- 注意力后端（SDPA/FP8/Triton）与 KV cache 量化可独立配置
- 扩展覆盖保形预测、Shapley 解释、无监督学习、TabEBM 合成数据

## 适用场景

- 用统一接口在多个表格基础模型间切换做分类/回归预测
- 在自己的表格数据上微调或从头预训练 ICL 类模型
- 对预测做 Shapley 解释或保形预测校准
- 在分布偏移下跨模型家族复现同一实验协议

## 场景标签

`微调` `模型训练` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: **TabKit** is an open-source PyTorch framework for defining, training, and running tabular foundation models. It pr
> L33: **Tabular foundation models (TFMs)** are neural networks pretrained on a wide range of tabular prediction tasks to 


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ef3d2a93a423` · [字段定义](../../DATASET.md)*
