# LAMDA-Tabular/TabKit

⭐ 62 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/LAMDA-Tabular/TabKit) · [官网](https://lamda-tabular.github.io/TabKit/) · 组织维护 · 中文 README

**表格基础模型的 PyTorch 定义与训练推理框架**

用于定义、训练和运行表格基础模型的 PyTorch 框架，收录 30 个模型家族、36 个变体（含 TabPFN、TabICL、Kumo、Lattice），通过 scikit-learn 风格接口提供分类与回归。核心机制包括：以 in-context learning 方式用标注行作支持集、不更新权重地对查询行预测；网络与预处理/集成/后处理分离；Trainer 支持从零预训练与微调；注意力后端与 KV cache 量化可独立配置。要求 Python 3.12+ 与 PyTorch 2.9+，从 PyPI 安装包 tfmkit。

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

- 36 个变体、30 个模型家族，统一通过 AutoModel.from_name 切换
- Trainer 支持从零预训练与微调预训练模型
- 注意力后端与 KV cache 量化（INT8/FP8）独立配置
- 扩展覆盖保形预测、可解释性、无监督学习、TabEBM 合成数据等

## 适用场景

- 在多个表格基础模型家族上以统一接口做分类与回归预测
- 为新的表格模型架构复用同一套 Trainer 与基准协议做预训练和评估
- 在 CPU 上训练小型模型或进行表格数据插补、离群检测、合成数据生成

## 场景标签

`微调` `推理引擎` `模型量化` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L20: **TabKit** is an open-source PyTorch framework for defining, training, and running tabular foundation models. It pr
> L33: **Tabular foundation models (TFMs)** are neural networks pretrained on a wide range of tabular prediction tasks to 
> L131: TabKit requires **Python 3.12+** and **PyTorch 2.9+**. Install `tfmkit` from PyPI and import it as `tabkit`.

## 星数曲线

```mermaid
xychart-beta
    title "LAMDA-Tabular/TabKit 星数(近 7 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 12 --> 66
    line [16, 32, 44, 55, 60, 61, 62]
```

2026-12-19 16 → 2026-12-25 62（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5d717d4ef503` · [字段定义](../../DATASET.md)*
