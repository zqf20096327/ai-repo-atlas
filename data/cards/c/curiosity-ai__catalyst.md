# curiosity-ai/catalyst

⭐ 866 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/curiosity-ai/catalyst) · 组织维护

**C# 开发者的高速 NLP 库：分词、实体识别与嵌入训练**

纯 C# 实现的自然语言处理库，目标 .NET 9/.NET 10，跨平台运行于 Windows/Linux/macOS/ARM。提供非破坏性分词、中日泰等多语言分词、命名实体识别（词表/规则/感知机）、词性标注、词形还原与语言检测；基于 Universal Dependencies 的预训练模型经 NuGet 语言包分发并支持惰性加载，另提供 FastText/StarSpace 嵌入训练与 MessagePack 二进制序列化。以 NuGet 包形式安装使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- >1M tokens/s 的 RegEx-free 分词（现代 CPU）
- 基于 Universal Dependencies v2.7 的预训练语言模型包
- 开箱即用的 FastText/StarSpace 词向量与文档向量训练
- 词表/规则/感知机三式命名实体识别与 PatternSpotter 自定义模式

## 适用场景

- 在 .NET 应用中做分词、词性标注与命名实体识别
- 训练自己的 FastText 词向量模型
- 构建多语言文本处理流水线并行处理大批文档
- 配合 HNSW/UMAP 做向量检索与降维

## 场景标签

 · 领域:自然语言处理/机器学习库

## 证据(README 行号)

> L4: _**catalyst**_ is a C# Natural Language Processing library built for speed. Inspired by spaCy's design, it brings pr
> L9: - Fast, modern pure-C# NLP library, targeting .NET 9 and .NET 10
> L13: - Named Entity Recognition (gazeteer, rule-based & perceptron-based)

## 星数曲线

```mermaid
xychart-beta
    title "curiosity-ai/catalyst 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-15", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 863 --> 867
    line [864, 865, 864, 865, 866, 866]
```

2026-12-04 864 → 2027-01-02 866（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `09dda302954b` · [字段定义](../../DATASET.md)*
