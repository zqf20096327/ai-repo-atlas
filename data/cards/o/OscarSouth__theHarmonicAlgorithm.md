# OscarSouth/theHarmonicAlgorithm

⭐ 120 · Haskell · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/OscarSouth/theHarmonicAlgorithm) · [官网](https://theHarmonicAlgorithm.com) · 个人维护

**给作曲者/现场演奏者的 Haskell 和声生成与现场编码系统**

以 Haskell 库实现的实时和声导航与进行生成系统，深度集成 TidalCycles 用于现场编码演奏。内置 Rules→Evaluation→Traversal 流水线，用基于 Yale Classical Archives Corpus 训练的马尔可夫链矩阵对和声状态排序，和声转换数据存于 Neo4j 图数据库；支持熵控制、作曲家风格混合、Macro 级 kinetics 曲式框架与算法化管弦乐配器。README 明确声明不使用 AI，仅基于计数与音乐理论。提供无数据库路径与 Docker 加载作曲家语料图两条运行路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Yale Classical Archives Corpus 训练的马尔可夫链矩阵排序和声进行
- 集成 TidalCycles 支持现场编码演奏与熵参数控制
- 作曲家风格混合（如 bach:30 debussy:70）与 Neo4j 图遍历后端
- Algorithmic Orchestration 生成可演奏的管弦乐记谱

## 适用场景

- 作为作曲辅助工具生成符合约束的和声进行
- 现场编码演出中实时演奏管弦乐与合成器
- 对古典与爵士语料中的和声运动进行分析研究
- 通过进度示例文件学习和声理论系统

## 场景标签

 · 领域:音乐/生成艺术

## 证据(README 行号)

> L14: ###### This codebase is an expression of my musical mind -- it provides structure for navigating through and intera
> L18: ranks it using a tailored 'cube' of Markov Chain matrices trained on the
> L34: No AI -- just counting and music theory.

## 星数曲线

```mermaid
xychart-beta
    title "OscarSouth/theHarmonicAlgorithm 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-23", "2027-01-02"]
    y-axis "stars" 118 --> 122
    line [121, 119, 119]
```

2026-12-03 121 → 2027-01-02 119（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `90ea5354fc96` · [字段定义](../../DATASET.md)*
