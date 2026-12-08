# cardmagic/classifier

⭐ 740 · Ruby · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/cardmagic/classifier) · [官网](https://rubyclassifier.com) · 组织维护

**Ruby 文本分类库：5 种算法、CLI 与预训练模型**

Ruby 生态的文本分类 Gem，提供 Naive Bayes、LSI、k-NN、Logistic Regression 四种分类器与 TF-IDF 向量化。LSI 走自带 C 扩展并在无扩展时回退纯 Ruby；支持流式训练多 GB 语料、可插拔持久化（文件/Redis/S3/SQL）与 n-gram、中日文分词器。附带 classifier 与 keywords 两个命令行工具，可用预训练模型免编码分类，也可经 Homebrew 独立安装 CLI。维护者列有多位作者，许可证为 LGPL 2.1。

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

- 5 种文本分类/向量化算法（Bayes/LSI/kNN/LR/TF-IDF）
- LSI 增量添加文档无需全量重建
- 流式训练与可插拔持久化（file/Redis/S3/SQL）
- classifier 与 keywords CLI 加预训练模型注册表

## 适用场景

- 在 Ruby 项目里做垃圾信息或情感分类
- 用 CLI 免代码快速给文本打标签
- 对大语料流式训练分类模型
- 对中日文文本用专用分词器建模

## 场景标签

 · 领域:机器学习/文本分类

## 证据(README 行号)

> L7: Text classification in Ruby. Five algorithms, native performance, streaming support.
> L118: ### Claude Code Plugin
> L131: - **Skill**: Claude automatically classifies text when you ask about spam, sentiment, or emotions

## 星数曲线

```mermaid
xychart-beta
    title "cardmagic/classifier 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-12-04", "2026-12-08"]
    y-axis "stars" 739 --> 742
    line [741, 740, 740]
```

2026-11-08 741 → 2026-12-08 740（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3f63abff2f91` · [字段定义](../../DATASET.md)*
