# iDiagoValeta/MonkeyGrab

⭐ 17 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/iDiagoValeta/MonkeyGrab) · 个人维护

**本地多语言 PDF 问答 RAG 系统，数据不出本机**

面向个人用户的本地 RAG 系统：对 PDF 做索引、检索与生成，全程在本机运行、无需 API key。管线为 MinerU 解析文档结构 → embeddinggemma-2 将文本与图像映射到同一语义空间 → FAISS 精确检索与 BM25 经 RRF 融合 → BGE-reranker-v2-m3 重排 → Ollama 模型生成答案。提供 Flask+React Web 界面与 Windows 桌面包；生成、聊天、上下文增强、RECOMP 压缩由四个独立的 Ollama 模型角色承担，可通过环境变量或界面切换模型。另有 rag-lite 分支面向 4 GB 显存 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 混合检索：FAISS 语义搜索 + Okapi BM25，经 RRF 融合与 cross-encoder 重排
- MinerU 保留文档结构、表格与图片，图像可作为可检索块
- 四个 Ollama 模型角色（生成/聊天/上下文增强/RECOMP）可分别配置
- 六边形架构，依赖规则由测试强制校验，无静默降级

## 适用场景

- 在本机对一批 PDF 做自然语言问答并查看引用原文
- 跨西班牙语/英语/瓦伦西亚语语料检索
- 在低显存 GPU 上运行精简版本地问答

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5:  A local, multilingual RAG system for querying PDF documents with open language models.
> L33: - **Local-first** — indexing, retrieval and generation all run on your hardware; Ollama provides the language model
> L80: hexagonal core under

## 星数曲线

```mermaid
xychart-beta
    title "iDiagoValeta/MonkeyGrab 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-02 16 → 2027-01-01 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `d6b8ef1511a8` · [字段定义](../../DATASET.md)*
