# Blandskron/KronDocs

⭐ 23 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Blandskron/KronDocs) · [官网](https://blandskron.github.io/KronDocs/) · 组织维护

**面向团队的开源 RAG 文档管理与问答平台**

开源文档智能与文档管理平台：上传并整理 PDF/DOCX/TXT/MD/OCR 等文档，本地 CPU 计算 E5 嵌入，PostgreSQL 16 + pgvector 存储向量，检索采用 pgvector 与全文检索的 RRF 混合融合，聊天回答附带可点击的来源引用，并可导出 PDF。支持 Groq 云端与 Ollama 本地两种 LLM 接入（界面内切换，无需改代码），附带 Google Drive 导入、多租户 RBAC、审计日志与 docker compose 一键部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：pgvector HNSW + FTS，经 Reciprocal Rank Fusion 融合，回答带 [Fuente N] 来源引用
- Groq 云端与 Ollama 本地双通道，界面内切换，本地模式无需商业 API key
- 本地 CPU 计算 multilingual-e5-small（384 维）嵌入，无 GPU 要求
- 多租户 RBAC、15 项细粒度权限与不可变审计日志

## 适用场景

- 搭建私有知识库并对文档提问，核验答案的页码/章节出处
- 在不把文档发给第三方的前提下用本地模型做生成式问答
- 导入 Google Drive 或 Obsidian/Logseq 集合并按内容检索
- 企业内按部门/角色分配文档并追踪访问审计

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: Plataforma de código abierto para inteligencia y gestión documental, desarrollada por **BLANDSKRON** (anteriormente 
> L31: |`01:01 – 01:22`|**4. Chat documental RAG híbrido con citas**|`/`|Fusión `pgvector` HNSW + FTS con Reciprocal Rank 
> L91: - **Modo básico (embeddings locales CPU + Groq opcional):** 4 GB de RAM libre y ~3 GB de disco (la primera compilac

## 星数曲线

```mermaid
xychart-beta
    title "Blandskron/KronDocs 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-26"]
    y-axis "stars" 11 --> 24
    line [12, 13, 14, 15, 16, 17, 18, 23, 20, 23, 23]
```

2026-11-27 12 → 2026-12-26 23（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d321c888bcba` · [字段定义](../../DATASET.md)*
