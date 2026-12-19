# dodo-labs-ai/apive

⭐ 97 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/dodo-labs-ai/apive) · [官网](https://apive.dev) · 组织维护

**为编码 agent 提供团队知识库检索的 MCP 记忆层**

开源（Apache-2.0，beta）的团队知识检索服务：通过连接器预先同步 Confluence、Jira、Teams、Notion、GitHub 文档与本地文件夹，把文档切分为带出处的段落并建立关键词与（可选）语义索引；编码 agent 经 MCP 搜索段落并获得原文链接，可按增量同步保持更新。0.4 起记忆写入功能移至云版，开源版仅保留同步与检索，单用户、仅监听本机、无账户认证。提供 Claude Code/Codex 插件与 Docker Compose 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 连接器同步 Confluence/Jira/Teams/Notion/GitHub/本地文件夹，支持增量与定时同步
- 段落级检索（关键词必选、嵌入模型可选）并附来源链接与上下文
- 经 MCP 供 agent 搜索，提供 Claude Code 与 Codex 插件
- 开源版本地运行、无需生成模型 key，仅需可选的嵌入模型 key

## 适用场景

- 让编码 agent 在改代码前检索团队的决策与规范并给出出处
- 把分散在 wiki、工单、聊天中的知识集中索引供 agent 查询
- 本地单人部署、数据不出机的知识检索层

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L13: Search for AI agents over everything your team writes down. Your docs,
> L36:  document is split into source passages. Agents search them over MCP by
> L144: Apive sits between the systems where your team writes things down and the

## 星数曲线

```mermaid
xychart-beta
    title "dodo-labs-ai/apive 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 96 --> 107
    line [106, 98, 97, 97]
```

2026-12-07 106 → 2026-12-19 97（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `35479c0006a2` · [字段定义](../../DATASET.md)*
