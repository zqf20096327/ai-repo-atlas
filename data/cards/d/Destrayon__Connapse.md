# Destrayon/Connapse

⭐ 24 · C# · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Destrayon/Connapse) · [官网](https://www.connapse.com) · 组织维护

**自托管的 AI 代理知识库：MCP 接入、混合检索与代理记忆**

面向 AI 代理的自托管知识库：将本地文件、SFTP、S3、Azure Blob、GitHub、Confluence 与 Jira 接入为可检索数据源，代理通过 MCP 服务器或 REST API 访问。提供向量+关键词的混合检索、可选 cross-encoder 重排、带日期与来源的代理记忆空间（个人/团队、含更正历史），以及按源系统权限裁剪搜索结果。内置 23 个命名 MCP 工具，基于 .NET 10、PostgreSQL、pgvector 与 MinIO，MIT 许可，Docker 一键部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 个命名 MCP 工具（搜索、文档、记忆、代码符号、审批等分组）
- 混合检索+可选重排器，自报 enterprise-v1 评测 nDCG@10 0.677
- 代理记忆空间：事实带日期与来源，更正保留历史，按权限过滤可见性
- 搜索结果按读者在源系统中的实际权限裁剪

## 适用场景

- 让 Claude Code、Cursor、VS Code 中的代理检索公司文档与工单
- 为代理提供跨会话的团队记忆空间并保留更正历史
- 在源系统权限约束下向不同用户/代理返回不同的检索结果
- 对 GitHub/Confluence/Jira 数据做带引用的 RAG 检索

## 场景标签

`Agent 记忆` `RAG` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L15: Connapse is a self-hosted knowledge base for AI agents. Point it at your files, SFTP servers, S3 buckets, Azure Blo
> L17: **Who it's for:** teams and developers who want Claude, Cursor, VS Code or their own agents to work from the compan

## 星数曲线

```mermaid
xychart-beta
    title "Destrayon/Connapse 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-16", "2026-12-23"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-24 23 → 2026-12-23 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `67f58cd2ab32` · [字段定义](../../DATASET.md)*
