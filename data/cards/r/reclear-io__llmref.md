# reclear-io/llmref

⭐ 16 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/reclear-io/llmref) · [官网](https://llmref.org) · 组织维护

**给 AI 编码工具提供版本化文档与语义检索的服务**

基于 llms.txt 标准的文档注册表与检索服务：对公开项目的文档按版本做快照爬取、规范化与嵌入，通过远程 MCP server（list_projects/list_versions/resolve_docs/search_docs 四个工具）、免费公共 API、TypeScript SDK 与 CLI 四种方式供接入。注册表文件可直接从 GitHub 以纯文件读取；上游许可不允许全文再分发时仅提供 llms.txt 与元数据、以片段方式保持可搜索。后端引擎（爬虫、嵌入、API 服务）尚未开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 远程 MCP server 提供四个检索工具，兼容 JSON 配置客户端
- 版本化快照存为可 diff 的纯文件（llms.txt/llms-full.txt/meta.json）
- 通过 issue 请求收录缺失项目，审批后自动生成快照 PR
- 保留许可的内容以片段搜索代替全文发布

## 适用场景

- 让 Claude Code/Cursor 等编码助手读取版本正确的文档
- 通过 API 为自己的工具查询库的版本化文档
- 请求收录 README 缺失的开源库

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L12: The quickest way to use LLM Reference is its **MCP server** - a remote endpoint that
> L114: The engine that produces this registry - the crawler, normalization, embedding,
> L125: - **npm** - `@llmref/sdk` · `@llmref/cli`

## 星数曲线

```mermaid
xychart-beta
    title "reclear-io/llmref 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-24"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-10 14 → 2026-12-24 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `2becc80fd0a3` · [字段定义](../../DATASET.md)*
