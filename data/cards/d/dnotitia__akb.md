# dnotitia/akb

⭐ 172 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/dnotitia/akb) · 组织维护

**给 AI agent 提供组织知识库记忆的 MCP 服务器**

AKB 是一个 PostgreSQL 原生的知识库服务，通过 MCP 协议供 agent 直接读写文档、表格与文件附件，以 URI 图组织关系，提供混合检索（dense + BM25 经 RRF 融合）、版本历史、基于 PG ACL 的 vault 级权限隔离。提供 `akb-mcp` stdio 代理兼容 Claude Code、Cursor、Windsurf 等 MCP 客户端，并附带 Claude Code/Codex 的生命周期插件注入会话记忆。许可为 BSL 1.1，可经 Docker Compose/Kubernetes 自托管，另有公开演示站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索 dense + BM25 经 RRF 融合，作者自报 LongMemEval-S Recall@5=98.4%
- vault 隔离由 PostgreSQL ACL 强制执行，支持 per-user/per-org/public 权限边界
- 文档以 Markdown + YAML frontmatter 存储，frontmatter relations 构成显式知识图
- 提供 Claude Code 与 Codex 的 agent 插件及 MCP stdio 代理

## 适用场景

- 为团队 agent 提供可读写的组织文档与工程 wiki 记忆库
- 在 Claude Code 会话中注入偏好与经验并自动写入回顾
- 自托管带权限隔离的多租户知识库供 MCP 客户端访问

## 场景标签

`RAG` `知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: > **Organizational memory for AI agents.** PostgreSQL-native knowledge base served
> L6: > over the **Model Context Protocol (MCP)** — agents read and write directly
> L91: tools (`akb_put`, `akb_search`, `akb_browse`, `akb_relations`, …) over a

## 星数曲线

```mermaid
xychart-beta
    title "dnotitia/akb 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 168 --> 173
    line [169, 170, 171, 172, 172]
```

2026-11-25 169 → 2027-01-02 172（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2baf4afe6580` · [字段定义](../../DATASET.md)*
