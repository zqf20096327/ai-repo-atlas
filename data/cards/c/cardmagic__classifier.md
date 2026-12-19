# cardmagic/classifier

⭐ 749 · Ruby · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/cardmagic/classifier) · [官网](https://rubyclassifier.com) · 组织维护

**Ruby 文本分类库：贝叶斯/LSI/KNN/逻辑回归/TF-IDF 及 CLI**

以 Ruby gem 形式提供文本分类能力，包含 Naive Bayes、LSI、k-NN、Logistic Regression 四种分类器与 TF-IDF 向量化，附带 `classifier` 与 `keywords` 两个命令行工具和预训练模型注册表。LSI 用内置 C 扩展加速并支持增量添加文档（Brand 算法），训练支持流式读取多 GB 数据，模型可持久化到文件、内存或自定义后端（Redis/S3/SQL），另提供 Rails 集成生成器与 Claude Code 插件。需 Ruby 3.3+ 才能使用 Ractor 并行批分类。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种分类器加 TF-IDF 向量化，含 `classifier`/`keywords` CLI 与预训练模型
- LSI 增量添加文档无需全量重建，C 扩展加速
- 流式训练支持多 GB 数据集，可插拔存储后端
- 支持中日文等分词器与 Ractor 并行批分类

## 适用场景

- 训练垃圾短信/评论情感分类模型并即时判别文本类别
- 用 keywords 命令从语料中提取 TF-IDF 关键词
- 在 Rails 应用中把训练好的分类模型存入数据库共享
- 无需 Ruby 项目，直接用 brew 安装 CLI 分类文本

## 场景标签

 · 领域:自然语言处理/机器学习库

## 证据(README 行号)

> L7: Text classification in Ruby. Five algorithms, native performance, streaming support.
> L141: classifier = Classifier::Bayes.new(:spam, :ham)
> L163: lsi.classify("My puppy barks")  # => "dog"

## 星数曲线

```mermaid
xychart-beta
    title "cardmagic/classifier 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 739 --> 750
    line [741, 740, 743, 746, 747, 748, 749, 749]
```

2026-11-20 741 → 2026-12-19 749（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `b2955b0d65db` · [字段定义](../../DATASET.md)*
