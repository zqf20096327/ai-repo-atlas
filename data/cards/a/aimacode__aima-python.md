# aimacode/aima-python

⭐ 8,898 · Jupyter Notebook · MIT · 推送 2026-12-02 · [GitHub](https://github.com/aimacode/aima-python) · [官网](https://aima.cs.berkeley.edu/) · 组织维护

**AIMA 教材算法的 Python 实现与配套笔记本**

实现 Russell 与 Norvig《人工智能：一种现代方法》（第 4 版）中的算法，覆盖搜索、博弈、CSP、逻辑、规划、概率、MDP、博弈论等章节，逐算法索引并配 pytest 测试与 Jupyter 演示笔记本。代码目标 Python 3.11+，需克隆仓库并附带 aima-data 数据集子模块；部分笔记本依赖 Graphviz 二进制，部分可选依赖（tensorflow/keras/opencv-python）尚无 3.13+ 轮子。笔记本可通过 Binder 或 JupyterLite 在浏览器中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按教材章节逐算法提供 Python 实现、伪代码链接与测试
- 每主题配 Jupyter 笔记本，jupytext 维护 .py 镜像
- 支持 Binder 与 JupyterLite 浏览器内免安装运行
- 附带 aima-data 数据集子模块

## 适用场景

- 对照 AIMA 教材学习并运行各章算法
- 为搜索、CSP、逻辑、规划等算法做代码级实验
- 在浏览器中通过 Binder/JupyterLite 浏览章节演示

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Python code for the book *Artificial Intelligence: A Modern Approach*.
> L21: The folder `notebooks/` holds the Jupyter notebooks that explain and demonstrate the code, one per topic plus the p
> L25: One row per algorithm, in the order of the book, with the same rows in every aimacode repository. Figure is the fig

## 星数曲线

```mermaid
xychart-beta
    title "aimacode/aima-python 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 8892 --> 8899
    line [8893, 8896, 8897, 8898]
```

2026-11-30 8,893 → 2026-12-04 8,898（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ddc1f76941af` · [字段定义](../../DATASET.md)*
