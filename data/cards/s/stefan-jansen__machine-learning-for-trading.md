# stefan-jansen/machine-learning-for-trading

⭐ 22,857 · Jupyter Notebook · MIT · 推送 2026-12-31 · [GitHub](https://github.com/stefan-jansen/machine-learning-for-trading) · [官网](https://ml4trading.io) · 个人维护

**量化交易书籍配套代码与六个 PyPI 包：从数据到实盘**

《Machine Learning for Trading》第三版的配套仓库：六个按工作流阶段划分的 Python 包（数据接入、特征工程、模型、诊断、回测、实盘部署），发布于 PyPI，可脱离书籍使用；书籍在九个市场上端到端运行同一流程，逐章目录提供实现笔记本。内容涵盖时间序列深度学习架构、强化学习、RAG、知识图谱、自主代理、交易成本与风险管理，强调 walk-forward 验证与多重检验问题。安装需 git clone 仓库并 pip 安装包，提供 Docker compose 形式，部分内容需真实算力或付费数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.2 天,年发版 5,17 位贡献者
- 涨星:近 1 天 **+28**(自 20261016 起算)

## 能力要点

- 六个 PyPI 包对应工作流各阶段，单一接口接入 24 家数据源
- 九个市场的端到端案例研究及运行日志
- 新增 PatchTST/iTransformer/Mamba 等时间序列架构与生成式 AI 章节
- 61 个面向编码代理的 agent skills，Apache-2.0 许可

## 适用场景

- 学习把机器学习模型落地为可运行交易策略的完整流程
- 用量化专用库构建防泄漏的特征工程与事件驱动回测
- 参考九个市场案例了解策略在何处有效、何处失效

## 场景标签

`金融量化` `强化学习` `RAG` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L7: ML4T is six Python packages, one per stage of that workflow, and the book that derives them. The
> L87: One directory per chapter, each opening with a guide that maps the chapter's sections onto the
> L170: **Read what this repository is, and what it is not first**: what reproduces

## 星数曲线

```mermaid
xychart-beta
    title "stefan-jansen/machine-learning-for-trading 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 22120 --> 22924
    line [22187, 22210, 22241, 22254, 22276, 22291, 22320, 22333, 22344, 22353, 22368, 22389, 22404, 22424, 22486, 22541, 22588, 22636, 22660, 22686, 22705, 22723, 22736, 22766, 22812, 22840, 22857]
```

2026-12-03 22,187 → 2027-01-01 22,857（+670）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `35d3622a3c72` · [字段定义](../../DATASET.md)*
