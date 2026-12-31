# Ascaronus/RAG

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Ascaronus/RAG) · [官网](https://ragengine.dev/) · 组织维护

**自托管检索服务：为 AI 助手与开发者统一检索项目知识**

自托管的检索服务，连接 GitHub/GitLab、Jira/Confluence、测试管理工具、日志、存储与消息平台等来源，构建自动更新的可搜索索引；检索采用 BM25 与语义嵌入的混合排序（RRF），返回带来源链接的片段而非生成答案，不依赖生成式 LLM。通过 REST API、MCP 服务器（19 个工具）与 Python/TypeScript SDK 供人或 AI agent 查询，支持多知识库、API key 权限范围、零停机重建索引等机制。CPU 运行，提供 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：BM25 + 嵌入语义匹配 + RRF 融合，含精确标识符加权
- MCP 服务器暴露 19 个工具，附 Python/TypeScript SDK 与 REST API
- 支持 9 类数据源的配置化接入与自定义 JSON 连接器
- 零停机重建索引（blue-green）与多嵌入模型并行索引

## 适用场景

- 为 AI agent 提供项目代码与文档的检索上下文
- 在团队分散的 Jira/Confluence/GitHub 资料中统一搜索
- QA 检索覆盖特定故障的测试用例
- 事故排查时搜索已知问题与相关日志

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L30: Use it as a standalone search API or as a knowledge retrieval layer for your favorite AI assistant. **You choose th
> L65: 3. **Search:** a person, application or AI agent submits a query via REST or MCP.
> L108: |REST, MCP and SDKs|Connect AI agents and custom applications: the MCP server exposes 19 tools, 2 resources and 2 

## 星数曲线

```mermaid
xychart-beta
    title "Ascaronus/RAG 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 16
    line [3, 14, 15, 15]
```

2026-12-10 3 → 2026-12-31 15（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4a465712760f` · [字段定义](../../DATASET.md)*
