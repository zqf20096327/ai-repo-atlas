# aimacode/aima-data

⭐ 284 · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/aimacode/aima-data) · [官网](https://aima.cs.berkeley.edu/) · 组织维护

**为 AIMA 教材算法配套的数据文件集**

aima-data 是《人工智能：一种现代方法》（AIMA）教材算法配套的数据文件仓库，供 aima-java、aima-python、aima-lisp 等各语言实现共用同一批数据。内容分四类：机器人定位的距离数据、机器学习数据集（如 iris.csv）、英文文本语料，以及逻辑问题（如以 DIMACS/CNF 格式编码的斑马谜题供 SAT 求解）。仓库本身只提供数据文件及其来源说明，不包含算法实现或运行代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类数据：机器人定位距离数据、机器学习数据集、英文文本、逻辑问题
- 同一数据文件可在 aima-java/aima-python/aima-lisp 等多个实现间复用
- 提供数据文件的来源描述（如 ascii-robotdata1.txt）

## 适用场景

- 为 AIMA 教材的算法实现提供标准测试数据
- 教学场景下复现书中的机器学习与逻辑求解示例

## 场景标签

 · 领域:AI 教育/数据集

## 证据(README 行号)

> L3: Data files for the algorithms of the book *Artificial Intelligence: A Modern Approach*.
> L8: 1. Range data for Robot Localization
> L45: `aima-python` · `aima-java` · `aima-csharp` · `aima-scala` · `aima-julia` · `aima-lisp` · `aima-javascript` · `aima

## 星数曲线

```mermaid
xychart-beta
    title "aimacode/aima-data 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-01"]
    y-axis "stars" 283 --> 285
    line [284, 284]
```

2026-11-30 284 → 2026-12-01 284（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9bc5aaf7b2f9` · [字段定义](../../DATASET.md)*
