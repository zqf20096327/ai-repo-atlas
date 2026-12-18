# opencog/agi-bio

⭐ 29 · Scheme · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/opencog/agi-bio) · 组织维护

**基于 OpenCog 工具集的基因组与蛋白质组数据挖掘研究库**

AGI-Bio 将 OpenCog 组件（MOSES 学习算法、PLN、模式挖掘）应用于基因组与蛋白质组学研究，提供 GeneNode/MoleculeNode 等 Atom 类型、外部知识库导入 AtomSpace 的脚本，以及把 MOSES 模型用于基因表达数据的脚本（区分二元表型类别）。其成果被 MOZI.AI 仓库使用并扩展为 SingularityNET 服务。构建需先安装 OpenCog AtomSpace，以 CMake 方式从源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 GeneNode 与 MoleculeNode 两种 Atom 类型
- knowledge-import 脚本将外部知识库导入 AtomSpace
- MOSES 模型脚本基于基因表达数据区分二元表型类别
- 被 MOZI.AI 仓库使用并扩展为 SingularityNET 服务

## 适用场景

- 在 AtomSpace 中表示与探索基因组/蛋白质组知识
- 用模式挖掘方法分析基因表达数据
- 构建 OpenCog 体系的生物信息学工具与服务

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L4: This includes experiments in applying MOSES, PLN, pattern mining
> L34:  models; such models distinguish binary phenotype categories based

## 星数曲线

```mermaid
xychart-beta
    title "opencog/agi-bio 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-17 29 → 2026-12-18 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `b40253329ad8` · [字段定义](../../DATASET.md)*
