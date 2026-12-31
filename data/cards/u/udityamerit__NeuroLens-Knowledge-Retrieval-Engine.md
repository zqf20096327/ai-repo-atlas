# udityamerit/NeuroLens-Knowledge-Retrieval-Engine

⭐ 12 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/udityamerit/NeuroLens-Knowledge-Retrieval-Engine) · [官网](https://udityamerit.github.io/NeuroLens-Knowledge-Retrieval-Engine/) · 个人维护

**多组织私有知识库 RAG 平台：传文档提问并返回带引用的回答**

由 FastAPI 后端与 React 前端组成的多组织 RAG 平台：团队可上传 PDF、DOCX、PPTX、图片、音视频及网页构建私有知识库，提问时检索相关段落交给 LLM，返回带引用来源的回答。检索采用 FAISS 向量与 BM25 混合搜索加 RRF 融合，并设相关性门槛。内置多租户隔离、OAuth SSO、角色管理、提示注入防护与配额限制。部署需 Python 3.12 与 Node.js 20+，LLM 密钥需自备。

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

- FAISS 向量 + BM25 混合检索，RRF 融合并设相关性门槛
- 回答仅展示答案实际引用的文档来源
- 支持扫描 PDF 与图片的视觉模型 OCR、音视频 Whisper 转录
- 多组织数据隔离、SSO 登录与提示注入防护

## 适用场景

- 团队内部文档问答，回答附引用来源
- 为不同客户/部门搭建互相隔离的知识库
- 将扫描件、音视频和网页一并纳入可检索库

## 场景标签

`文档问答` `RAG` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L17: NeuroLens lets a team build a private knowledge base and chat with it. Each **organisation** has its own library of
> L20: **cites the documents it used**.

## 星数曲线

```mermaid
xychart-beta
    title "udityamerit/NeuroLens-Knowledge-Retrieval-Engine 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-01 12 → 2026-12-31 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `a5d3542ccca1` · [字段定义](../../DATASET.md)*
