# LAMDA-Tabular/TabKit

⭐ 60 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/LAMDA-Tabular/TabKit) · [官网](https://lamda-tabular.github.io/TabKit/) · 组织维护 · 中文 README

**表格基础模型的 PyTorch 定义与运行框架，覆盖训练到推理**

开源 PyTorch 框架，用于定义、训练和运行表格基础模型（TFM），内置 30 个模型家族、36 个变体的原生实现（含 TabPFN、TabICL、Kumo、Lattice 等），通过 scikit-learn 风格接口提供分类与回归预测。网络与预处理、集成、后处理分离，Trainer 支持从零预训练与微调，并可切换注意力后端与 KV cache 量化。要求 Python 3.12+ 与 PyTorch 2.9+，从 PyPI 安装或源码 editable 安装。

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

- 30 个模型家族、36 个变体的原生 PyTorch 实现，统一 scikit-learn 风格接口
- Trainer 支持从零预训练与检查点微调，可复用数据生成器与基准协议
- 预处理/后处理以 ProcessingRecipe 形式可插拔，跨模型家族复用
- 注意力后端与 KV cache 量化（fp8/int8）可独立配置

## 适用场景

- 在表格分类/回归任务上调用 TabPFN 等预训练基础模型做预测
- 研究者在统一接口下对比和开发新的表格模型架构
- 对表格预测做 Shapley 解释、共形校准、异常检测等扩展应用
- 在 CPU 或 GPU 环境下预训练小型表格模型

## 场景标签

`模型训练` `微调` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: **TabKit** is an open-source PyTorch framework for defining, training, and running tabular foundation models. It pr
> L33: **Tabular foundation models (TFMs)** are neural networks pretrained on a wide range of tabular prediction tasks to 
> L35: **TabKit** implements each architecture as a PyTorch module and exposes it through a scikit-learn-style interface f

## 星数曲线

```mermaid
xychart-beta
    title "LAMDA-Tabular/TabKit 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 12 --> 64
    line [16, 32, 44, 55, 60]
```

2026-12-19 16 → 2026-12-23 60（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0bbfb38c6fcc` · [字段定义](../../DATASET.md)*
