# dodo-labs-ai/apive

⭐ 92 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/dodo-labs-ai/apive) · [官网](https://apive.dev) · 组织维护

**为 coding agent 提供团队知识检索与引用的记忆层**

开源版的团队知识同步与检索服务：通过连接器预同步 Confluence、Jira、Notion、Teams、文档站、本地文件夹等来源，将文档切分为带出处链接的片段并建立索引，agent 经 MCP 进行关键词检索，配置 embedding 模型后支持语义检索，结果均带来源引用。单用户本地运行，仅监听 127.0.0.1，无账号认证，不需要生成模型；提供 Claude Code/Codex 插件与任意 MCP 客户端接入方式。团队共享工作区与 Memory 功能由托管的 Team Cloud Edition 提供，尚在筹备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预同步多来源（Confluence/Jira/Notion/GitHub/Teams/本地文件夹）并统一索引
- MCP 检索返回片段级结果并附来源链接，可展开上下文或全文核验
- 关键词检索无需模型 API key，配置 embedding 模型后支持语义检索
- 源变更时替换片段、删除已确认删除的文档，保持索引最新

## 适用场景

- 让 Claude Code/Codex/Cursor 回答时引用团队 wiki 与工单
- 本地索引公开文档站供 agent 检索并给出页面出处
- 定时同步团队知识源，保持 agent 可检索内容不过期

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L28:  document is split into source passages. Agents search them over MCP by
> L38: - **Runs on your machine.** The open-source edition is Apache-2.0 and
> L220: - The open-source edition runs for one person on one machine. It has no

## 星数曲线

```mermaid
xychart-beta
    title "dodo-labs-ai/apive 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-28"]
    y-axis "stars" 91 --> 107
    line [106, 98, 97, 92, 92]
```

2026-12-07 106 → 2026-12-28 92（-14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3c9932df154d` · [字段定义](../../DATASET.md)*
