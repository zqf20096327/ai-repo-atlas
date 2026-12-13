# cardmagic/classifier

⭐ 746 · Ruby · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/cardmagic/classifier) · [官网](https://rubyclassifier.com) · 组织维护

**Ruby 文本分类库：五种算法、CLI 与预训练模型注册表**

Ruby 生态的文本分类库，提供 Naive Bayes、LSI、k-NN、Logistic Regression 四种分类器与 TF-IDF 向量化，附 `classifier` 和 `keywords` 两个命令行工具及预训练模型（如垃圾短信识别）。LSI 采用 Brand 增量算法避免整索引重建，性能部分由内置 C 扩展加速（不可用时回退纯 Ruby）；支持流式训练多 GB 数据集、可插拔持久化后端（文件/内存内置，Redis/S3 等自定义）、n-gram 分词与批量分类。通过 RubyGems 或 Homebrew 安装，另有 Claude Code 插件形式。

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

- 四种分类器 + TF-IDF 向量化，附 classifier/keywords 两个 CLI
- LSI 增量添加文档无需整索引重建，C 扩展加速并回退纯 Ruby
- 流式训练支持多 GB 数据集，持久化后端可插拔（文件/内存/自定义）
- 支持 n-gram、日文/中文分词器与 Ractor 批量并行分类

## 适用场景

- 垃圾短信/评论情感等文本二分类
- 训练自己的分类模型并保存为 JSON 复用
- 用 TF-IDF 提取语料的重点关键词
- 在 Claude Code 中以技能方式调用文本分类

## 场景标签

 · 领域:机器学习/自然语言处理

## 证据(README 行号)

> L7: Text classification in Ruby. Five algorithms, native performance, streaming support.
> L40: classifier -r sms-spam-filter "You won a free iPhone"

## 星数曲线

```mermaid
xychart-beta
    title "cardmagic/classifier 星数(近 4 点)"
    x-axis ["2026-11-14", "2026-12-04", "2026-12-12", "2026-12-13"]
    y-axis "stars" 739 --> 747
    line [741, 740, 743, 746]
```

2026-11-14 741 → 2026-12-13 746（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c9c320b6739a` · [字段定义](../../DATASET.md)*
