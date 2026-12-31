# cardmagic/classifier

⭐ 751 · Ruby · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/cardmagic/classifier) · [官网](https://rubyclassifier.com) · 个人维护

**Ruby 开发者的文本分类库：五算法加 CLI 与预训练模型**

以 Ruby gem 形式提供的文本分类库，实现 Naive Bayes、LSI、k-NN、Logistic Regression 四种分类器与 TF-IDF 向量化，LSI 使用内置原生 C 扩展并在不可用时回退纯 Ruby。提供 `classifier` 与 `keywords` 两个命令行工具，可加载预训练模型（如短信垃圾过滤）或从文件训练；支持流式训练、可插拔持久化（文件/内存/Rails 数据库）、n-gram 与中日文分词器、基于 Ractor 的批量分类。Rails 集成生成器仅测试于 SQLite，无行级锁。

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

- 四种分类器加 TF-IDF 向量化，单 gem 安装
- classifier/keywords 两个 CLI，含预训练模型直接分类
- 流式训练支持多 GB 数据集；持久化后端可插拔（file/memory/自定义）
- LSI 增量添加文档无需全量重建；批量分类可跨 Ractor 并行

## 适用场景

- 在 Ruby/Rails 应用中做垃圾信息或情感分类
- 命令行直接调用预训练模型分类文本
- 用 TF-IDF 从语料中提取关键词权重
- 对大语料文件做流式训练

## 场景标签

 · 领域:机器学习/文本分类

## 证据(README 行号)

> L9: Text classification in Ruby. Five algorithms, native performance, streaming support.
> L44: classifier -r sms-spam-filter "You won a free iPhone"
> L326: This one. `classifier` supports Naive Bayes, LSI, k-Nearest Neighbors, Logistic

## 星数曲线

```mermaid
xychart-beta
    title "cardmagic/classifier 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-28", "2026-12-31"]
    y-axis "stars" 739 --> 752
    line [741, 740, 743, 746, 747, 748, 749, 750, 751]
```

2026-12-01 741 → 2026-12-31 751（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `80186277c6f3` · [字段定义](../../DATASET.md)*
