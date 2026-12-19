# emptymalei/deep-learning

⭐ 28 · Python · 推送 2026-11-16 · [GitHub](https://github.com/emptymalei/deep-learning) · [官网](https://emptymalei.github.io/deep-learning) · 个人维护

**个人深度学习学习笔记站点：以叙事式条目整理时序预测等知识**

作者个人数字花园（datumorphism）之外的知识整理仓库，内容以 Markdown 为主，覆盖时间序列预测、评估指标、熵/KL 散度、RNN/注意力等主题，通过 Zensical（MkDocs 后继）构建为 dl.leima.is 站点。构建只需 uv；笔记本环境用 Python 3.14 与 Poetry 2，jupytext 同步 .py 与 .ipynb，构建与 CI 不执行笔记本。含浏览器端交互式讲解组件（回测窗口、CRPS、DTW、位置编码等）与 marimo WebAssembly playground。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器端交互组件：backtest、CRPS、KL、DTW、位置编码等可视化
- 构建发布 llms.txt 与每页 Markdown 副本，供 AI 助手阅读
- 每个 PR 自动构建并发布预览站点
- jupytext 同步源码与笔记本，输出以 notebook-outputs/ 归档

## 适用场景

- 阅读时序预测与深度学习的讲解式学习材料
- 为 AI 助手提供 llms.txt/Markdown 版本以检索页面内容
- 学习数字花园类站点的构建与 PR 预览工作流

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: I do not have a finished blueprint yet. But I have a framework in my mind: I want to consolidate some of my thoughts
> L115: The build publishes `llms.txt`, `llms-full.txt` and a Markdown copy of every page (`<page URL>index.md`), configur

## 星数曲线

```mermaid
xychart-beta
    title "emptymalei/deep-learning 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-20 28 → 2026-12-19 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `09c818ada69f` · [字段定义](../../DATASET.md)*
