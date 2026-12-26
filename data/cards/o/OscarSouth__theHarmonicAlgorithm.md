# OscarSouth/theHarmonicAlgorithm

⭐ 119 · Haskell · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/OscarSouth/theHarmonicAlgorithm) · [官网](https://theHarmonicAlgorithm.com) · 个人维护

**面向作曲者/演奏者的 Haskell 算法和声进行生成系统**

以 Haskell 库实现的和声生成系统，深度集成 TidalCycles 供现场编码使用。核心为「规则→评估→遍历」管线：从 10,000 余首古典与爵士作品学习的转移概率（存于 Neo4j 图数据库）中生成和声进行，并用熵参数控制熟悉的进行与意外跳跃之间的平衡。无数据库时可用内置 consonance 回退路径运行。四大组成部分包括和声引擎、算法化管弦乐编配、宏观曲式框架 Spectral Narrative 及 Octatripentatonics 和声体系。README 明确声明不使用 AI，仅靠计数与乐理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 Yale Classical Archives Corpus 训练的 Markov 链矩阵生成和声进行
- Haskell 库 + TidalCycles 现场编码集成，可在演出中实时演奏
- Neo4j 图数据库存储 8,441 首古典与 2,614 首爵士作品的和声转移，支持作曲家风格加权混合
- 熵参数与约束系统控制生成结果的熟悉度与探索性

## 适用场景

- 作为作曲辅助工具生成和声进行
- 在现场编码演出中实时演奏和声与编配
- 对古典/爵士和声进行分析与器乐学习
- 混合不同作曲家的和声风格做创作实验

## 场景标签

 · 领域:音乐/算法作曲与生成音乐

## 证据(README 行号)

> L16: The Harmonic Algorithm system, intergrated with TidalCycles, generates
> L18: ranks it using a tailored 'cube' of Markov Chain matrices trained on the
> L34: No AI -- just counting and music theory.

## 星数曲线

```mermaid
xychart-beta
    title "OscarSouth/theHarmonicAlgorithm 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-23", "2026-12-26"]
    y-axis "stars" 118 --> 122
    line [121, 119, 119]
```

2026-11-27 121 → 2026-12-26 119（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `bebaa7ce420a` · [字段定义](../../DATASET.md)*
