# TomasArancibia1/secure-rag-pipeline

⭐ 3 · PLpgSQL · MIT · 推送 2026-12-06 · [GitHub](https://github.com/TomasArancibia1/secure-rag-pipeline) · 个人维护

**基于 n8n 的权限感知 RAG 流水线：按用户等级检索并引用作答**

由五个 n8n 工作流组成的问答流水线，对 Google Drive 中的文档做权限感知的检索增强问答：文本切块与向量存于 Supabase (pgvector)，权限通过 Postgres 的 RPC 过滤与行级安全（RLS）依据 JWT 在数据库层强制执行，默认拒绝访问；检索到的分块作为不可信数据处理，包裹在限定符内并做注入提示防护，答案须引用已交付分块且数字须出现在其中。嵌入与生成可用 Ollama 本地运行。工作流内节点与运行时消息为西班牙语，仅支持 Google Docs、文本层 PDF、.md、.txt，无 OCR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 权限在数据库层强制：搜索 RPC 按 JWT 等级过滤，叠加 RLS 双重屏障
- 注入防护：检索分块以不可信内容包裹，引用与数字核验（默认 bloquear 模式）
- 安全删除与同步：显式 PostgREST 操作符、keyset 分页、默认 dry-run
- 嵌入与生成可用 Ollama 本地运行，文档文本不出本机

## 适用场景

- 让团队按访问等级查询 Google Drive 文档并给出带引用的答案
- 需要本地运行嵌入与生成以避免文本外发的场景
- 验证检索泄漏（预期泄漏数为 0）与评估检索质量的回归测试

## 场景标签

`RAG` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Five n8n workflows that implement a **permission-aware retrieval-augmented Q&A** over documents stored in Google Dri
> L60: - **Permissions are enforced in the database, not in n8n.** The caller's levels are `abierto` plus `perfiles.nivele

## 星数曲线

```mermaid
xychart-beta
    title "TomasArancibia1/secure-rag-pipeline 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1c79a6afd4fe` · [字段定义](../../DATASET.md)*
