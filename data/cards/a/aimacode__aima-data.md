# aimacode/aima-data

⭐ 286 · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/aimacode/aima-data) · [官网](https://aima.cs.berkeley.edu/) · 组织维护

**AIMA 教材算法配套的数据文件集合**

Russell 与 Norvig《人工智能：一种现代方法》配套算法所用数据文件的仓库，设计为供 aima-java、aima-python、aima-lisp、aima-javascript 等多语言实现共用同一份数据。数据分为五类：机器人定位测距数据、机器学习数据集（iris.csv、orings.csv 等）、文本语料、逻辑问题（CNF 格式 Zebra 谜题）、OpenStreetMap 地图（柏林/罗马尼亚等样例）。仓库列出各文件清单与说明，接受贡献并记录作者信息。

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

- 五类数据：测距数据、机器学习数据集、文本、逻辑问题、OpenStreetMap 地图
- 同一份数据文件可供 aima-java/aima-python/aima-lisp/aima-javascript 等实现共用
- 含 CNF（DIMACS 风格）编码的 Zebra 谜题用于 SAT 求解
- OpenStreetMap 地图样例来自 aima-java 的 aimax-osm 项目

## 适用场景

- 为 AIMA 教材各语言实现练习加载统一的测试数据
- 教学场景中使用 iris、orings 等经典数据集演示机器学习算法
- SAT 求解实验使用现成的 CNF 谜题数据

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Data files for the algorithms of the book *Artificial Intelligence: A Modern Approach*.
> L6: The data is divided into five types:
> L4: The idea is that the same data files can be used with any of the implementations: `aima-java`, `aima-python`, `aima-

## 星数曲线

```mermaid
xychart-beta
    title "aimacode/aima-data 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 283 --> 287
    line [284, 285, 286, 286]
```

2026-12-04 284 → 2027-01-02 286（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `245ace6ee385` · [字段定义](../../DATASET.md)*
