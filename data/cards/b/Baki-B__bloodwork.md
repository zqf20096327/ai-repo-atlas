# Baki-B/bloodwork

⭐ 5 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Baki-B/bloodwork) · [官网](https://baki-b.github.io/bloodwork/) · 个人维护

**给数据表做体检的 Python 工具：发现数据问题并生成修复代码**

读取 csv/tsv/json/jsonl/arff 等表格数据，输出实验室报告式的数据质量检查结果，覆盖 37 类检查：答案泄漏、错误标签、重复行、异常值、时间漂移等。机制上内置一个测试模型对可疑列做有无对比评分，从列名、表内约束和用户/助手提供的注释推断列语义，正常范围基准来自 3,087 个公开数据集的统计，并生成带注释的修复脚本。需 Python 3.10 与 pandas 2.0+，浏览器版无需安装，数据不离开本机。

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

- 37 类检查覆盖表格、列、答案列与双文件场景（泄漏/污染/漂移等）
- 内置测试模型给出量化评分而非形容词（有列 100 分、无列 71 分）
- 基于 3,087 个公开数据集统计的正常范围基准
- --repair 生成逐条注释的修复脚本，支持 pandas/polars/notebook

## 适用场景

- 训练模型前检查数据集是否有目标泄漏或标签错误
- 检查训练集与测试集之间是否存在污染或分布漂移
- 拿到陌生 csv 后快速了解其中有哪些数据质量问题
- 为发现的每个问题获取可运行的修复代码

## 场景标签

`数据分析` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L8: **A blood test for datasets.** Hand in a table, get a lab report: what is out of range, why it matters, and the code
> L39: “Possible leakage” does not help anybody decide. bloodwork has a small model of its own and lets it take exams: wit
> L130: report = bloodwork.check(df, target="survived")  # pandas, polars or a file name. Shows itself in a notebook

## 星数曲线

```mermaid
xychart-beta
    title "Baki-B/bloodwork 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-30 5 → 2027-01-02 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6f59e9cd65e3` · [字段定义](../../DATASET.md)*
