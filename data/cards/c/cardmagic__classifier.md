# cardmagic/classifier

⭐ 743 · Ruby · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/cardmagic/classifier) · [官网](https://rubyclassifier.com) · 个人维护

**Ruby 开发者的文本分类库：Bayes/LSI/KNN/LR/TF-IDF 加 CLI**

Ruby 生态的文本分类 Gem，提供 Naive Bayes、LSI（含增量添加的 Brand 算法）、k 近邻、Logistic Regression 四种分类器与 TF-IDF 向量化。附 classifier 与 keywords 两个命令行工具，可用预训练模型免代码分类，或从文件训练自有模型。LSI 走捆绑的 C 扩展加速，无扩展时回退纯 Ruby；模型持久化支持文件/Redis/S3/SQL 等可插拔后端，训练支持流式读取多 GB 数据集。许可为 LGPL 2.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 4 种分类器 + TF-IDF 向量化，附 classifier/keywords 两个 CLI
- 增量 LSI 无需全量重建，C 扩展加速且可回退纯 Ruby
- 可插拔持久化（文件、Redis、S3、SQL）与流式训练
- 批分类支持 Ractor 并行，Ruby 4.0 起完全并行

## 适用场景

- 在 Ruby 项目里给文本打垃圾/情感等标签
- 用命令行和预训练模型快速过滤垃圾短信
- 对语料做 TF-IDF 关键词打分与提取
- 把中文/日文文本经自定义分词器接入分类流程

## 场景标签

 · 领域:机器学习/自然语言处理

## 证据(README 行号)

> L7: Text classification in Ruby. Five algorithms, native performance, streaming support.
> L139: classifier = Classifier::Bayes.new(:spam, :ham)
> L143: classifier.classify("Cheap pills!")  # => "Spam"

## 星数曲线

```mermaid
xychart-beta
    title "cardmagic/classifier 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-04", "2026-12-12"]
    y-axis "stars" 739 --> 744
    line [741, 740, 743]
```

2026-11-13 741 → 2026-12-12 743（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `80e47b1febf2` · [字段定义](../../DATASET.md)*
