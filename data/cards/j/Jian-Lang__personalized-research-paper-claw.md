# Jian-Lang/personalized-research-paper-claw

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/Jian-Lang/personalized-research-paper-claw) · [官网](https://jianlang.org/html/research-paper-claw) · 个人维护 · 中文 README

**为研究者提供个性化顶会论文发现、精读笔记与领域画廊的本地系统**

以 Obsidian 为载体的本地优先科研学习系统，包含两条工作流：Daily Conf Paper Delivery 按 topics/keywords/排除项打分筛选内置的顶会录用列表（NeurIPS、ICML、ICLR、CVPR、ACL、ECCV、EMNLP 2026），按游标每日增量推荐并生成摘要笔记；Research Paper Noter 对用户指定的论文生成可修订的结构化精读笔记，并组织为个人合集或可导出 HTML 的领域研究画廊。系统声明不代写论文、不自动跑实验，阅读决策由用户主导，机器只处理重复性比较与整理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 topics/keywords/排除项与 min_score 阈值的本地打分筛选，含 score_breakdown 可解释
- 内置 7 个 2026 顶会录用列表，运行时不联网抓取会议数据
- 每会议维护扫描游标，跨日增量续扫
- 笔记可组织为领域研究画廊并一键导出可独立分享的 HTML 页面

## 适用场景

- 每天从顶会录用列表中筛出与自己研究方向相关的论文
- 对自己选定精读的论文生成并长期维护结构化笔记
- 按领域整理相关工作并导出页面与导师/同学分享

## 场景标签

`知识库管理` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L5: A local-first research and learning system in which a **Research Agent** proactively advances paper discovery, filte
> L43: - 📬 **Daily Conf Paper Delivery** remembers your fine-grained preferences, finds genuinely worthwhile work in conti
> L50: **Scope:** Personalized Research Paper Claw does not write papers or run experiments automatically. It focuses on p

## 星数曲线

```mermaid
xychart-beta
    title "Jian-Lang/personalized-research-paper-claw 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-27", "2026-12-20"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-21 19 → 2026-12-20 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `987fbee49b5b` · [字段定义](../../DATASET.md)*
