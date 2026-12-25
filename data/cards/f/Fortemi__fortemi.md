# Fortemi/fortemi

⭐ 32 · Rust · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/Fortemi/fortemi) · 组织维护

**自托管 AI 知识库：混合检索+知识图谱+多模态摄取**

以 Rust + PostgreSQL 实现的智能数据库，将组织数据转化为可检索、可关联、带出处的结构。核心机制：BM25 全文检索与稠密向量经 RRF 融合并用 MMR 重排；>70% 嵌入相似度自动建链生成知识图谱（SNN/PFNET/Louvain）；13 个提取适配器处理图像、音频（Whisper 转录+说话人分离）、视频、3D 模型等。面向需要隐私优先、边缘部署的个人与团队，提供 Docker 无头服务与 HotM 桌面安装包两种形态，支持 Ollama 等多推理后端热切换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：BM25 + 稠密向量 + RRF 融合 + MMR 多样性重排
- 知识图谱自动建链：SNN 评分、PFNET 稀疏化、Louvain 社区检测
- 13 个多模态提取适配器（视觉、Whisper 转录、说话人分离、视频场景）
- 44 个 MCP agent 工具，兼容 Ollama/OpenAI/OpenRouter/llama.cpp 多后端

## 适用场景

- 在本地或边缘环境自托管团队文档与笔记知识库
- 为 AI agent 提供 MCP 工具接入的记忆与检索后端
- 让图片、音视频、邮件、表格中的内容变为可搜索知识
- 构建带知识图谱与自动关联的 RAG 应用

## 场景标签

`知识库管理` `RAG` `知识图谱` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L34: Fortémi is an intelligent database for AI-ready applications: a normalized data schema plus data-science and proces
> L76: - **Hybrid search** — BM25 + dense vectors + RRF fusion with MMR diversity reranking
> L86: - **Multi-provider inference** — Ollama, OpenAI, OpenRouter, llama.cpp with hot-swap runtime configuration

## 星数曲线

```mermaid
xychart-beta
    title "Fortemi/fortemi 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-22", "2026-12-25"]
    y-axis "stars" 28 --> 33
    line [30, 29, 30, 31, 32, 32]
```

2026-11-26 30 → 2026-12-25 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5267147ff5ed` · [字段定义](../../DATASET.md)*
