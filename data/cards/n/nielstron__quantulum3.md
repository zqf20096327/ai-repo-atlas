# nielstron/quantulum3

⭐ 152 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/nielstron/quantulum3) · [官网](https://nielstron.github.io/quantulum3/) · 个人维护

**从非结构化文本中提取数量与单位的 Python 库**

Python 3 库，从非结构化文本中提取数量、度量及其单位，能基于上下文区分相似单位（如时间与角度的 minutes）。解析基于规则与确定性正则表达式，可在约 1ms 内处理一个数量；歧义消解可选用基于 potion-base-8M 的紧凑注意力分类器（int8 ONNX，11 MB），否则回退到词重叠启发式。包含 290+ 单位、75+ 实体，支持复合数量、区间、口头读法转换、JSON 导入导出与自定义单位。需 Python 3.11+。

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

- 规则+正则的确定性解析，速度约 1ms/数量
- 可选 potion 注意力模型消歧（准确率 90.3%），无则回退启发式
- 290+ 单位、75+ 实体，与 Wikipedia 实体关联
- 支持自定义单位/实体加载与训练自定义消歧模型

## 适用场景

- 从大量文本语料中批量抽取数量与度量
- 需要可复现、可调规则的单位解析场景
- 将数量转为口语化文本（语音场景）
- 处理含自定义单位的领域文本

## 场景标签

 · 领域:自然语言处理/信息抽取

## 证据(README 行号)

> L9: Python library for information extraction of quantities, measurements
> L12: fine-tuned language model.
> L29: - **reliability**: quantum is based on reliable rules and deterministic regular expressions that you can freely ada

## 星数曲线

```mermaid
xychart-beta
    title "nielstron/quantulum3 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-10", "2026-12-16", "2026-12-19"]
    y-axis "stars" 149 --> 154
    line [150, 151, 153, 152, 152]
```

2026-11-20 150 → 2026-12-19 152（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `92cd0f041afc` · [字段定义](../../DATASET.md)*
