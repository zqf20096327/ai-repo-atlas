# nielstron/quantulum3

⭐ 152 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/nielstron/quantulum3) · [官网](https://nielstron.github.io/quantulum3/) · 个人维护

**从非结构化文本中抽取数量与单位的 Python 库**

从非结构化文本中抽取数量、度量及其单位，能结合上下文区分形似单位（如时间的 minutes 与角度的 minutes）。包含 290+ 单位与 75+ 实体，单位/实体对齐到 Wikipedia 页面；支持无量纲数字、拼写数字、区间与不确定度，可导出/导入 JSON，转换为口语读法。歧义消解默认用词重叠启发式，安装可选 potion 依赖后使用 11 MB 的 int8 ONNX 紧凑注意力分类器（约 1.1 ms，90.3% 准确率），并支持自定义单位/实体与训练自定义消歧模型。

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

- 从文本抽取数量与单位，输出数值、单位、原文表面与位置区间
- 基于 potion-base-8M 的 int8 ONNX 紧凑注意力模型做单位歧义消解，无依赖时回退词重叠启发式
- 290+ 单位、75+ 实体，与 Wikipedia URI 对齐，支持自定义单位/实体加载
- 提供 JSON 导出/导入与口语化读法输出（to_spoken）

## 适用场景

- 从报告或文章中批量抽取带单位的数值
- 为语音系统把数量转成可朗读文本
- 在 NLP 管道中解析数量并区分歧义单位
- 扩展自定义领域单位后做领域文本解析

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: Python library for information extraction of quantities, measurements
> L12: fine-tuned language model.
> L171: A compact attention model on top of `potion-base-8M` token vectors (int8 ONNX)

## 星数曲线

```mermaid
xychart-beta
    title "nielstron/quantulum3 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 149 --> 154
    line [150, 151, 153, 152, 152]
```

2026-11-18 150 → 2026-12-17 152（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b27f04c8e1b4` · [字段定义](../../DATASET.md)*
