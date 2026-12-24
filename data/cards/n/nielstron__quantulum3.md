# nielstron/quantulum3

⭐ 152 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/nielstron/quantulum3) · [官网](https://nielstron.github.io/quantulum3/) · 个人维护

**从非结构化文本中抽取数量与单位的 Python 库**

quantulum3 是从非结构化文本中抽取数量、度量及其单位的 Python 库，能基于上下文消歧相似单位（如时间的 minutes 与角度的 minutes），内置 290+ 单位与 75 个实体并与 Wikipedia 对齐。核心机制为规则与确定性正则表达式，可选安装 `quantulum3[potion]` 启用基于 potion-base-8M（int8 ONNX）的紧凑神经分类器做消歧，未安装时回退词重叠启发式。支持复合量解析、JSON/字典导出导入、口语化输出与自定义单位扩展。要求 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从文本抽取数量与单位，输出带原文表面与位置信息的 Quantity 对象
- 290+ 单位、75 个实体，与 Wikipedia 实体 URI 对齐
- 可选 potion 神经分类器（int8 ONNX，11 MB）做单位消歧，否则回退启发式
- 支持自定义单位/实体加载与消歧模型训练脚本

## 适用场景

- 从大批量文本语料中抽取数量与度量信息
- 需要确定性、可复现解析结果而非调用 LLM 的文本处理管线
- 把解析结果转成口语化表达用于语音播报
- 扩展自定义单位到已有解析体系中

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: Python library for information extraction of quantities, measurements
> L12: fine-tuned language model.

## 星数曲线

```mermaid
xychart-beta
    title "nielstron/quantulum3 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-10", "2026-12-16", "2026-12-24"]
    y-axis "stars" 149 --> 154
    line [150, 151, 153, 152, 152]
```

2026-11-25 150 → 2026-12-24 152（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ef6ba0ad6922` · [字段定义](../../DATASET.md)*
