# Blandskron/KronDocs

⭐ 23 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Blandskron/KronDocs) · [官网](https://blandskron.github.io/KronDocs/) · 组织维护

**基于生成式 AI 的开源文档智能管理平台**

开源文档管理与智能平台，支持上传 PDF/DOCX/TXT/MD 等（含 OCR），本地 CPU 计算 E5 嵌入，PostgreSQL 16 + pgvector 存储，混合检索（pgvector HNSW + FTS，RRF 融合），带来源引用的文档问答、Google Drive OAuth 导入、PDF 导出、多租户 RBAC 与审计日志。可选用 Groq 云端或本地 Ollama（CPU 模型目录）作为生成后端，另有 Knowledge Studio、多步 Agent 与 Deno 沙箱 Code Mode 等可选模块。Docker Compose 一键部署。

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

- RAG 混合检索（pgvector HNSW + FTS + RRF）与 [Fuente N] 引用定位
- 本地 CPU E5 嵌入与 Ollama 本地模型选项，无需商业 API key 即可运行
- 多步 Agent 与 Code Mode，Deno --deny-all 沙箱及人工审批
- 多租户管理、15 项细粒度权限与不可变安全审计日志

## 适用场景

- 组织内部文档库并按内容提问、核对来源
- 通过 Google Drive 导入 Obsidian/Logseq 等知识库
- 本地运行模型、文档不出内网的使用场景
- 多公司/多部门文档分发、审阅与签名记录

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: Plataforma de código abierto para inteligencia y gestión documental, desarrollada por **BLANDSKRON** (anteriormente 
> L31: |`01:01 – 01:22`|**4. Chat documental RAG híbrido con citas**|`/`|Fusión `pgvector` HNSW + FTS con Reciprocal Rank 

## 星数曲线

```mermaid
xychart-beta
    title "Blandskron/KronDocs 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 11 --> 24
    line [12, 13, 14, 15, 16, 17, 18, 23, 20, 23, 23]
```

2026-11-26 12 → 2026-12-24 23（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3ad615ff86a1` · [字段定义](../../DATASET.md)*
