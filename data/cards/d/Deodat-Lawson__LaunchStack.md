# Deodat-Lawson/LaunchStack

⭐ 900 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Deodat-Lawson/LaunchStack) · 个人维护

**自托管的 AI 文档摄取/RAG/知识图谱引擎与 Next.js 参考应用**

TypeScript 编写的 AI 应用引擎，以端口化的包 bricks 组成：文档摄取、OCR、RAG 检索、知识图谱（Neo4j 同步）、LLM 抽象与后台任务（事务性 outbox + worker）。以 Next.js 参考应用呈现完整装配：用户可上传文档、组织并对话，支持按角色（owner/admin/member/viewer）的工作流与证据引用。聊天模型通过统一的 CHAT_BASE_URL/OpenAI 兼容协议接入，嵌入服务无默认配置需显式提供。包尚未发布到 npm，现阶段通过本仓库运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 端口化包架构：engine 聚合 + 13 个 pipeline 垂直组合
- 文档摄取走事务性 outbox，由独立 worker 处理（含 OCR/转录/归档展开）
- 混合检索、重排与权限范围的引用输出
- 两条命令自托管：install.sh + launchstack setup，自动生成密钥与 HTTPS

## 适用场景

- 自托管一个可上传文档并对话的知识库实例
- 以包形式把 RAG/摄取/图谱能力嵌入自己的 Next.js 应用
- 基于 pgvector 与 Neo4j 做混合检索与知识图谱同步

## 场景标签

`RAG` `文档问答` `知识图谱` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: **A TypeScript engine for AI-native applications.** Ingestion, OCR, RAG, knowledge graph, LLM abstractions, and back
> L158: |`@launchstack/llm`|unpublished|Structured output, guardrails, chat configuration, model providers and embeddings.
> L162: |`@launchstack/retrieval`|unpublished|Hybrid retrieval, reranking and permission-scoped citations.|

## 星数曲线

```mermaid
xychart-beta
    title "Deodat-Lawson/LaunchStack 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-18", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 895 --> 901
    line [896, 897, 898, 899, 900, 900]
```

2026-11-08 896 → 2026-12-08 900（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `d00fad00d27d` · [字段定义](../../DATASET.md)*
