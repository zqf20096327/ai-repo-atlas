# cardmagic/classifier

⭐ 749 · Ruby · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/cardmagic/classifier) · [官网](https://rubyclassifier.com) · 组织维护

**Ruby 文本分类库：五种算法、CLI 与预训练模型**

Ruby 生态的文本分类库，提供 Naive Bayes、LSI、kNN、Logistic Regression 四种分类器与 TF-IDF 向量化，附带 classifier 和 keywords 两个命令行工具及预训练模型注册表（如短信垃圾过滤）。LSI 使用自带 C 扩展加速并支持增量训练；训练支持流式处理多 GB 语料；模型可持久化到文件、内存或通过 Rails generator 存入数据库（生成器仅在 SQLite 上测试）。可通过 Homebrew 安装 CLI，无需 Ruby 项目。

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

- 四种分类器加 TF-IDF 向量化，含 classifier 与 keywords 两个 CLI
- LSI 增量训练（Brand 算法，无需全量重建）与自带 C 扩展加速
- 流式训练支持多 GB 数据集，持久化后端可插拔（文件/内存/Rails/自定义）
- 提供 Claude Code 插件（skill 自动调用与斜杠命令）

## 适用场景

- 用预训练模型直接检测短信垃圾信息
- 训练自定义正负样本模型给评论/文本分类
- 用 keywords 命令对语料做 TF-IDF 关键词打分
- 在 Rails 应用中把训练好的模型存数据库共享使用

## 场景标签

 · 领域:自然语言处理/文本分类

## 证据(README 行号)

> L7: Text classification in Ruby. Five algorithms, native performance, streaming support.
> L168: lsi.classify("My puppy barks")  # => "dog"

## 星数曲线

```mermaid
xychart-beta
    title "cardmagic/classifier 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-26"]
    y-axis "stars" 739 --> 750
    line [741, 740, 743, 746, 747, 748, 749, 749]
```

2026-11-27 741 → 2026-12-26 749（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `69b7a68c4256` · [字段定义](../../DATASET.md)*
