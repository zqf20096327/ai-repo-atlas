# samfoy/pi-knowledge-search

⭐ 11 · TypeScript · MIT · 推送 2026-10-29 · [GitHub](https://github.com/samfoy/pi-knowledge-search) · 个人维护

**为 pi 编码 agent 提供本地文件语义+关键词混合搜索工具**

pi 编辑器的扩展：对本地文本/markdown 目录建立向量嵌入与 SQLite FTS5 关键词双路索引，查询经倒数排名融合合并结果，并向 LLM 注册 knowledge_search 与 kb_read 两个可调用工具，支持 wikilink 引用解析。会话启动时注入知识库目录+关键词概览，索引仅随会话启动或手动命令同步，会话中的文件修改需重启或 /knowledge-reindex 才可检索。嵌入后端可选 OpenAI、OpenAI 兼容本地服务、AWS Bedrock 或 Ollama，还可挂接 Bedrock Knowledge Bases 作为额外搜索源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向量余弦相似度与 BM25（SQLite FTS5）双路并行检索，RRF(k=60) 融合排序
- kb_read 支持 [[wikilink]]、裸名与相对路径解析，多匹配时给出消歧提示
- 嵌入后端可切换：OpenAI/OpenAI 兼容/AWS Bedrock/Ollama 本地模型
- 会话启动注入 TF-IDF 关键词的目录概览；支持 Bedrock Knowledge Bases 合并检索

## 适用场景

- 让 pi agent 用自然语言检索本地笔记和文档库
- 检索 Obsidian 风格 vault 中 [[wikilink]] 关联的笔记内容
- 用 Ollama 本地嵌入模型离线建立知识索引
- 把 AWS Bedrock Knowledge Bases 结果与本地文件检索合并

## 场景标签

`编码 Agent` `知识库管理` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L3: Hybrid search over local files for pi. Indexes directories of text/markdown files using vector embeddings **and** SQ
> L83: 4. **Embedding provider** — OpenAI, OpenAI-compatible (local/self-hosted), AWS Bedrock, or Ollama
> L191: 2. Registers a `knowledge_search` tool the LLM calls with natural language queries

## 星数曲线

```mermaid
xychart-beta
    title "samfoy/pi-knowledge-search 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-09 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8f7dcdf2f0f2` · [字段定义](../../DATASET.md)*
