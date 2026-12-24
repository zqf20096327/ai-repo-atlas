# warifmust/maktabah-knowledge-base

⭐ 14 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/warifmust/maktabah-knowledge-base) · 个人维护

**即插即用的伊斯兰 RAG 知识库（圣训/祷词/教法/经注）向量数据**

提供多套预计算向量嵌入的伊斯兰知识库，覆盖圣训、祷词、教法、经注类别，嵌入统一使用 openai/text-embedding-3-large（1024 维 Cosine），包含阿拉伯语与英语文本。数据以 .jsonl.gz 与 .snapshot 形式经 GitHub Releases 发布，附带导入脚本可直接导入 Qdrant、pgvector、ChromaDB、sqlite-vec 等，并给出向其他向量库迁移的通用格式说明。嵌入模型与维度绑定，跨模型使用需用包内原始文本重新嵌入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预计算向量嵌入，导入向量库无需重新嵌入
- 支持 Qdrant/pgvector/ChromaDB/sqlite-vec 及任意向量库的 .jsonl.gz 通用格式
- 统一使用 text-embedding-3-large 1024 维嵌入，附 manifest.json 记录模型与维度
- 构建流程含来源校验、Vision OCR、结构感知分块与双层检索 QA

## 适用场景

- 为伊斯兰知识问答 RAG 应用快速导入现成向量数据
- 在 n8n/Dify 等无代码平台中挂载圣训或祷词知识库
- 用 LangChain/LlamaIndex 等框架构建自定义检索应用

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: Open-source, plug-and-play Islamic RAG knowledge bases (**Hadith, Dua, Fiqh, Tafsir**) with pre-computed vector embe
> L7: All KBs use `openai/text-embedding-3-large` (`1024`-dim Cosine) with Arabic + English text unless noted otherwise.

## 星数曲线

```mermaid
xychart-beta
    title "warifmust/maktabah-knowledge-base 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 9 --> 15
    line [10, 12, 13, 14, 14]
```

2026-12-02 10 → 2026-12-24 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `c3088da57dc2` · [字段定义](../../DATASET.md)*
