# Kaiohz/mcp-raganything

⭐ 15 · Python · 推送 2026-11-28 · [GitHub](https://github.com/Kaiohz/mcp-raganything) · 个人维护

**面向 agent 的多模态 RAG 服务：REST API + MCP 服务器**

将 RagAnything 与 LightRAG 封装为提供 REST API 与 MCP 服务器（FastAPI）的多模态 RAG 服务，支持图检索与经典 RAG（多查询生成 + LLM-as-judge 评分）两条路径；文件存取走 MinIO，索引进 PostgreSQL/pgvector，按项目用独立 working_dir 隔离。同时托管 MCP 服务器注册表（CRUD 及从 OpenAPI/Swagger 动态生成 MCP 服务器），并实现 JWT/Logto 与按用户 API key 的双认证、行级安全与按用户 LLM 凭据解密。依赖 composable-agents 共享表；生产部署依赖配套 compose 栈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双检索路径：LightRAG 图检索与经典 RAG（多查询 + LLM-as-judge）
- MCP 服务器注册表：注册外部 MCP 服务器并从 OpenAPI/Swagger 动态生成
- 双认证（Logto JWT / 按用户 API key）+ 行级安全 + 按用户 RAG 隔离
- 按用户 LLM 凭据（Fernet 解密 user_llm_settings 表）与 agent scope 隔离

## 适用场景

- 让支持 MCP 的 agent（如 composable-agents）调用多模态 RAG 能力
- 多用户环境下按用户隔离文档索引与 LLM 凭据
- 通过注册表让 agent 动态发现并生成新的 MCP 服务器

## 场景标签

`RAG` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L3: Multi-modal RAG service exposing a REST API and MCP server for document indexing and knowledge-base querying, powere
> L5: The service also hosts the **MCP server registry** — a CRUD API for registering external MCP servers and generating 

## 星数曲线

```mermaid
xychart-beta
    title "Kaiohz/mcp-raganything 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f4753584f75b` · [字段定义](../../DATASET.md)*
