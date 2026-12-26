# brunoamaral/gregory-ai

⭐ 59 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/brunoamaral/gregory-ai) · [官网](https://gregory-ai.com/) · 个人维护

**面向科研人员的论文追踪与 ML 相关性筛选系统**

GregoryAI 是一个基于 Django 的系统，用机器学习与自然语言处理追踪临床研究并识别与患者福祉相关的论文。通过 RSS 或手动方式添加来源（如 PubMed 及任意公开网站），经 pipeline 产出文章摘要（takeaways）与 AI 相关性评分，结果可通过静态站点、REST API 或多种 RSS feed 查看；内置订阅管理、Postmark 事务邮件（48 小时管理员摘要、每周摘要、临床试验通知）、Metabase 看板，并支持用 train_models 命令以 pubmed_bert/lgbm_tfidf/lstm 等算法重训练模型。构建 ML 模型需 2GB swap，小内存服务器需跳过部分步骤。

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

- ML 识别相关研究并生成文章 takeaways 与相关性评分
- RSS/API/静态站点多路输出，含 6 种 RSS feed
- 订阅管理与 Postmark 邮件（管理员摘要/周报/临床试验通知）
- train_models 命令支持 pubmed_bert、lgbm_tfidf、lstm 算法与伪标签自训练

## 适用场景

- 持续追踪 PubMed 等来源中特定疾病领域的临床研究
- 用训练好的模型自动筛出相关论文并推送订阅邮件
- 搭建面向团队的文献监测 API 与看板
- 为多发性硬化等研究主题自动生成文献 RSS feed

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: Gregory is an AI system that uses Machine Learning and Natural Language Processing to track
> L20: 1. Machine Learning to identify relevant research
> L189: `--skip` leaves steps out, by command name: repeat it or separate names with commas. `get_takeaways` and `predict_

## 星数曲线

```mermaid
xychart-beta
    title "brunoamaral/gregory-ai 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-13", "2026-12-26"]
    y-axis "stars" 57 --> 60
    line [58, 59, 59]
```

2026-11-27 58 → 2026-12-26 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6fb31c46dd87` · [字段定义](../../DATASET.md)*
