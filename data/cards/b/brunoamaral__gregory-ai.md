# brunoamaral/gregory-ai

⭐ 59 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/brunoamaral/gregory-ai) · [官网](https://gregory-ai.com/) · 个人维护

**给科研团队追踪临床研究并用 ML 过滤相关论文的工具**

基于 Django 的科研论文追踪系统：通过 RSS 或手动添加来源（如 PubMed 及任意公开网站）抓取临床研究文献，用机器学习模型（pubmed_bert、lgbm_tfidf、lstm）预测文章相关性并生成摘要。输出渠道包括静态站点（build.py）、Django Rest Framework 提供的公共/私有 API 及多种 RSS feed。内置订阅者管理、Postmark 邮件推送（管理员 48 小时摘要、每周摘要、临床试验通知）、Metabase 看板，以及带伪标签自训练选项的模型重训练管理命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 机器学习预测文章相关性，支持 pubmed_bert/lgbm_tfidf/lstm 多算法训练
- RSS/API/静态站点多渠道输出，并可生成按作者、主题、类别的 feed
- 订阅者管理与三类定时邮件（管理员摘要/每周摘要/临床试验通知）
- docker compose 附带 Metabase 容器用于构建看板

## 适用场景

- 持续追踪特定疾病领域（如多发性硬化）的新发表研究
- 筛选并定期向利益相关者推送相关文献邮件
- 为团队建立研究文献的公共 API 与订阅 feed

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: Gregory is an AI system that uses Machine Learning and Natural Language Processing to track
> L20: 1. Machine Learning to identify relevant research
> L283: It's useful to re-train the machine learning models once you have a good number of articles flagged as relevant.

## 星数曲线

```mermaid
xychart-beta
    title "brunoamaral/gregory-ai 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-13", "2027-01-02"]
    y-axis "stars" 57 --> 60
    line [58, 59, 59]
```

2026-12-04 58 → 2027-01-02 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7bfc95b8c1f1` · [字段定义](../../DATASET.md)*
