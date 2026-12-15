# Gramscii-Git/semantic-chapters

⭐ 4 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Gramscii-Git/semantic-chapters) · [官网](https://gramscii.com) · 个人维护

**面向 RAG 开发者的语义分章索引库：聚类段落并构建带证据的摘要索引**

以 Python 库和 CLI 形式提供的语义文档索引工具：按嵌入相似度将文档段落聚类为主题（Ward 层次切割 + 余弦 silhouette 选主题数），逐节生成摘要并用逐字引文校验其确实出自源片段，最终建立可搜索的索引，检索时返回原始 chunk ID。分组命令使用预备嵌入在本地运行；生成、验证与嵌入端点通过 OpenAI 兼容接口配置，支持 vllm 与 llama.cpp 两种 API，带检查点续跑与重试机制。分组使用段落数量的二次方内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ward 层次聚类 + cosine silhouette 自动选择主题数，可选 min_size/max_size 约束
- 摘要经逐字引文核验（Unicode 归一化比对）与独立验证调用，未通过节可标记为 unverified
- checkpoint 数据库持久化，相同配置可续跑；索引写入原子化
- CLI 支持 vllm（默认）与 llama.cpp 两种 OpenAI 兼容端点，用服务端 tokenizer 计数

## 适用场景

- 为 RAG 系统构建按主题组织的文档索引并保留原始出处
- 为长文档生成逐条带引文证据的章节摘要
- 在本地 vllm/llama.cpp 端点上离线完成索引构建与检索

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L6: Semantic Chapters groups document passages by embedding similarity, verifies summaries against quoted source passage
> L28: Prepare a JSON file with the document metadata, settings, chunk IDs, passage text, and embeddings. Use the sample b

## 星数曲线

```mermaid
xychart-beta
    title "Gramscii-Git/semantic-chapters 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-14 4 → 2026-12-15 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `f254bb1c48ef` · [字段定义](../../DATASET.md)*
