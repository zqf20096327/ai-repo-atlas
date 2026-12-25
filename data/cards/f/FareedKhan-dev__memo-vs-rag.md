# FareedKhan-dev/memo-vs-rag

⭐ 11 · Jupyter Notebook · MIT · 推送 2026-11-28 · [GitHub](https://github.com/FareedKhan-dev/memo-vs-rag) · [官网](https://medium.com/gitconnected/44c98908a609) · 个人维护

**复现 MeMo 论文并与 RAG 在 MuSiQue 上对照评测的研究仓库**

按论文文本从零实现 MeMo（Memory as a Model）：冻结大模型作为 Executive，通过三阶段协议向一个微调出的 1.5B Memory 提问，语料知识经 Generator 五步转成问答对训练进小模型权重。仓库提供 memokit 包、32 节课程笔记本，以及全部实验记录；预置 sha 封存的假设清单与 36 个系统的评测结果，笔记本可从本地缓存完整回放，无需 API key 与 GPU。完整复现需付费 API、48GB GPU 的 Linux 机器，并有硬预算上限与 STOP 文件控制花费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- memokit 包约 3000 行 Python，含 60 个基于假模型的离线测试
- 预注册假设以 SHA-256 封存，评测前判定规则固定
- 所有模型调用记录落盘，笔记本回放免费且无需 key
- 硬预算上限与 STOP 文件控制复现花费

## 适用场景

- 学习 MeMo 论文方法的逐步实现过程
- 对比记忆型模型与多种检索方案在同一协议下的表现
- 在预置缓存上免费回放全部实验结果

## 场景标签

`模型评测` `RAG` `教程课程` `微调` · 领域:评测与运维

## 证据(README 行号)

> L18: We built the whole method from the paper's text, ran it on 200 MuSiQue test questions, and tested every claim
> L26: - **A course notebook**, `notebook/memory_as_a_model.ipynb`, 32 sections and
> L29: - **Every record behind the notebook's numbers**: the Generator's pairs, the training sets, all 36 evaluated

## 星数曲线

```mermaid
xychart-beta
    title "FareedKhan-dev/memo-vs-rag 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 4 --> 12
    line [5, 8, 9, 10, 11, 11]
```

2026-12-10 5 → 2026-12-25 11（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `ec332deb28fd` · [字段定义](../../DATASET.md)*
