# inboxpraveen/Context-Search-Engine

⭐ 16 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/inboxpraveen/Context-Search-Engine) · [官网](https://inboxpraveen.github.io/projects/project-1.html) · 个人维护

**自托管文档混合检索引擎：BM25+语义搜索并解释每条结果**

自托管在本地文档上的搜索引擎：索引 PDF/DOCX/PPTX/Markdown 等格式，监视文件夹变动并自动更新索引。检索支持三种策略——SQLite FTS5 上的 BM25 关键词、sentence-transformers 句向量、以及二者经倒数排名融合的 hybrid 模式，可选用 cross-encoder 重排。每条结果返回页码、字符级片段、各阶段得分与置信标签。单进程单 SQLite 文件运行，附带 Web UI、REST API、CLI 与 Python 库接口，无语言模型参与生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25+向量检索+RRF 融合，可选 cross-encoder 重排
- 每条结果给出页码、字符区间、各检索器排名与置信标签
- 文件夹监视自动索引，定期重扫覆盖网络共享
- eval 命令在自有标注查询上对比策略（recall/MRR/nDCG）

## 适用场景

- 在本地 PDF/Word/幻灯片资料库中按语义检索并定位到原文页码
- 给自己的标注集评测不同检索策略的效果
- 内网环境中自托管文档搜索，数据不出本机

## 场景标签

`语义搜索` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: contextsearch is a self-hosted search engine for your own documents. Point it at a folder of PDFs, Word and PowerPoi
> L16: - Searches three ways: `lexical` (BM25 on SQLite FTS5), `dense` (any sentence-transformers model, several at once i

## 星数曲线

```mermaid
xychart-beta
    title "inboxpraveen/Context-Search-Engine 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c7920498265c` · [字段定义](../../DATASET.md)*
