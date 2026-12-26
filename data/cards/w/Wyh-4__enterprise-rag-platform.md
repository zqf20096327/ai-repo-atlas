# Wyh-4/enterprise-rag-platform

⭐ 66 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Wyh-4/enterprise-rag-platform) · 个人维护 · 中文 README

**企业私有化多模态 RAG 知识库平台，文档入库可问答**

面向企业内部文档的私有化部署 RAG 平台，由 FastAPI 服务端、Vue3 Web 端与 Electron Windows EXE 三端组成。支持 PDF（含扫描件 OCR）、Word、Excel、PPT、图片等 14 种扩展名入库，检索采用 BM25/TF-IDF 稀疏加稠密向量的 RRF 融合，问答为 SSE 流式输出并附脚注式来源引用，无命中时明示不编造。内置多知识库三级成员权限、审计日志、限流与密钥加密，Docker Compose + Caddy 一键部署，实测 2 GB 服务器稳态内存约 387 MB。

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

- 多格式入库：PDF/Word/Excel/PPT/图片 OCR，含魔数校验与压缩炸弹防护
- 混合检索：BM25/TF-IDF + 稠密向量加权 RRF 融合，可选 Cross-Encoder 重排序
- 流式问答附来源引用，无命中断言反幻觉
- 三端交付：FastAPI 服务端 + Vue3 Web + Electron Windows EXE

## 适用场景

- 企业内部文档私有化部署为可问答知识库
- 多团队分库管理文档并按角色控制读写权限
- 内网或单服务器环境自托管，数据不出企业

## 场景标签

`RAG` `文档问答` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L11: **Yunfan** is a **private, multimodal Retrieval-Augmented Generation (RAG) knowledge-base platform** for enterprise
> L13: - **Ingest everything**: PDF (text + OCR for scanned pages), Word, Excel, PPT, TXT/Markdown/CSV, and images (OCR) —
> L14: - **Retrieve smart**: hybrid sparse BM25/TF-IDF + dense vectors (float16, mmap) with weighted RRF fusion, no-hit as

## 星数曲线

```mermaid
xychart-beta
    title "Wyh-4/enterprise-rag-platform 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 10 --> 71
    line [15, 43, 66, 66]
```

2026-12-23 15 → 2026-12-26 66（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1c05133805cf` · [字段定义](../../DATASET.md)*
