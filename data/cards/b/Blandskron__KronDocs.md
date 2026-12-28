# Blandskron/KronDocs

⭐ 23 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Blandskron/KronDocs) · [官网](https://blandskron.github.io/KronDocs/) · 组织维护

**面向企业的 RAG 文档智能平台：上传文档并带引用提问**

开源文档智能与管理平台，支持上传 PDF/DOCX/OCR 等格式文档，提供向量+全文混合检索（pgvector HNSW + FTS + RRF 融合）与带 [Fuente N] 引用的文档问答。嵌入在 CPU 上用 multilingual-e5-small 本地计算；LLM 可选 Groq 云端或 Ollama 本地（qwen2.5:3b、gemma2:2b 等 CPU 目录）。含 KronIAM 身份认证、多租户 RBAC（15 项细粒度权限）、Google Drive OAuth 导入、PDF 导出、审计日志，以及可选的多步 Agent、Deno 沙箱 Code Mode 与 Knowledge Studio 生成模块。Docker Compose 一键部署。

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

- 混合检索：pgvector HNSW + FTS + RRF，回答带可核查引用
- 本地 CPU 嵌入（E5）与 Ollama 本地生成，可离线运行且不经第三方
- KronIAM 统一认证 + 多租户 RBAC + 持久化安全审计日志
- 可选多步 Agent、Deno 沙箱 Code Mode、Knowledge Studio 与只读 MCP 服务器

## 适用场景

- 搭建带引用溯源的企业内部文档问答系统
- 用 Ollama 本地模型处理敏感文档，数据不出内网
- 从 Google Drive/Obsidian 批量导入并管理文档库
- 按企业/部门做多租户权限隔离与变更审计

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: Plataforma de código abierto para inteligencia y gestión documental, desarrollada por **Blandskron** (anteriormente 
> L11: La web usa React y TypeScript. KronIAM administra la identidad y once servicios de aplicación cubren el espacio de 
> L33: |`01:01 – 01:22`|**4. Chat documental RAG híbrido con citas**|`/`|Fusión `pgvector` HNSW + FTS con Reciprocal Rank 

## 星数曲线

```mermaid
xychart-beta
    title "Blandskron/KronDocs 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-28"]
    y-axis "stars" 11 --> 24
    line [12, 13, 14, 15, 16, 17, 18, 23, 20, 23, 23]
```

2026-11-29 12 → 2026-12-28 23（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4ec51759aa80` · [字段定义](../../DATASET.md)*
