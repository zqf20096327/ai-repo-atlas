# Blandskron/KronDocs

⭐ 23 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Blandskron/KronDocs) · [官网](https://blandskron.github.io/KronDocs/) · 组织维护

**面向文档管理者的开源 RAG 文档智能与问答平台**

开源文档智能平台，由 Blandskron 开发：加载 PDF/DOCX/OCR 等文档，本地计算多语言 E5 嵌入，PostgreSQL 16 + pgvector 存储向量，支持向量与全文混合检索（RRF 融合）并生成带可溯源引用的上下文对话。提供 Google Drive OAuth 导入、多租户 RBAC（15 项细粒度权限）、审计日志、PDF 导出、SM-2 间隔复习与测验模块。通过 Docker Compose 一键部署，可选 Groq 云端或 Ollama 本地（无 GPU 要求）作为 LLM 后端，嵌入计算仅用 CPU。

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

- 本地 CPU 计算 multilingual-e5-small 嵌入（384 维），pgvector HNSW + FTS 混合检索
- 对话引用 [Fuente N] 可定位到页码/章节并在查看器中直接跳转
- 支持 Groq 云端 / Ollama 本地切换（界面内操作，无需改代码或重启容器）
- 多租户 RBAC、KronIAM 身份管理、不可变安全审计日志

## 适用场景

- 在本地环境对 PDF/DOCX 文档库做语义检索并提问
- 在完全不接入第三方云端服务的模式下运行文档问答
- 管理多公司/多部门的文档权限分配与审批签名
- 从知识库生成执行摘要、技术报告和证据表格并导出 Markdown/CSV/PDF

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: Plataforma de código abierto para inteligencia y gestión documental, desarrollada por **Blandskron** (anteriormente 
> L33: |`01:01 – 01:22`|**4. Chat documental RAG híbrido con citas**|`/`|Fusión `pgvector` HNSW + FTS con Reciprocal Rank 

## 星数曲线

```mermaid
xychart-beta
    title "Blandskron/KronDocs 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-27"]
    y-axis "stars" 11 --> 24
    line [12, 13, 14, 15, 16, 17, 18, 23, 20, 23, 23]
```

2026-11-28 12 → 2026-12-27 23（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e1f6cab45b0b` · [字段定义](../../DATASET.md)*
