# nielstron/quantulum3

⭐ 151 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/nielstron/quantulum3) · [官网](https://nielstron.github.io/quantulum3/) · 个人维护

**从非结构化文本中抽取数量与测量单位的 Python 库**

Python 3 库，从非结构化文本中提取数量、度量及其单位，能基于上下文区分形近单位（如时间/角度的 minutes），内置超过 290 个单位与 75 个实体并与 Wikipedia 对齐。数量对象保留原文表面形式与位置，可导出为字典/JSON。歧义消解默认用词重叠启发式，安装 potion 附加依赖后使用基于 ONNX 的小型注意力分类器。支持口语化输出、自定义单位/实体加载，以及消解模型的训练流程。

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

- 从文本提取数量、单位与实体，并给出 Wikipedia URI 对齐
- 小型注意力分类器（potion-base-8M, int8 ONNX）做上下文歧义消解，准确率 90.3%
- 支持 to_spoken 口语化输出与字典/JSON 导入导出
- 可通过 add_custom_unit 或 JSON 文件加载自定义单位与实体

## 适用场景

- 从报告或文章中批量抽取带单位的数量信息
- 将文本中的度量转为口语播报形式
- 为领域文本扩展自定义单位与实体后做解析

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: Python library for information extraction of quantities, measurements
> L12: fine-tuned language model.
> L169: A compact attention model on top of `potion-base-8M` token vectors (int8 ONNX)

## 星数曲线

```mermaid
xychart-beta
    title "nielstron/quantulum3 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-26", "2026-12-08"]
    y-axis "stars" 149 --> 152
    line [150, 151, 151]
```

2026-11-08 150 → 2026-12-08 151（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7b5e399144a8` · [字段定义](../../DATASET.md)*
