# cardmagic/classifier

⭐ 751 · Ruby · LGPL-2.1 · 推送 2027-01-01 · [GitHub](https://github.com/cardmagic/classifier) · [官网](https://rubyclassifier.com) · 个人维护

**Ruby 本地文本分类库：训练并运行朴素贝叶斯/LSI/KNN 等模型**

一个 Ruby gem，在用户提供的样本上训练经典文本分类模型（Naive Bayes、Logistic Regression、LSI、k-NN）并提供 TF-IDF 向量化，全部本地运行，无 Python、无外部 API、无模型服务。附 classifier 与 keywords 两个命令行工具及预训练模型注册表（如 sms-spam-filter），支持流式训练多 GB 数据、可插拔持久化（文件/内存/自定义 Redis/S3/SQL 后端）、n-gram 及中日文分词器、Rails 集成生成器与 Ractor 批量并行分类。LSI 通过原生 C 扩展加速；运行仅需 Ruby 3.3+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | LGPL-2.1 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个分类器（Naive Bayes/LR/LSI/kNN）+ TF-IDF 向量化，纯本地推理
- classifier 与 keywords 两个 CLI 工具及预训练模型（如 SMS 垃圾信息过滤）
- 流式训练支持超过内存规模的数据集，可插拔持久化后端
- LSI 增量添加（Brand 算法）与原生 C 扩展加速

## 适用场景

- 在 Ruby 项目里训练垃圾信息过滤器或文档打标器
- 工单与意图路由的分类
- 用 LSI 做相似文档检索与语义聚类
- 用 keywords 命令提取关键词与词项权重

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: Need a spam filter, a document tagger, or support-ticket and intent routing in Ruby? The `classifier` gem trains cla
> L63: |**Algorithms**|✅ 4 classifiers + TF-IDF vectorization|❌ 2 classifiers only|

## 星数曲线

```mermaid
xychart-beta
    title "cardmagic/classifier 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 739 --> 752
    line [741, 740, 743, 746, 747, 748, 749, 750, 751, 751]
```

2026-12-03 741 → 2027-01-02 751（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b5604dc6e2a3` · [字段定义](../../DATASET.md)*
