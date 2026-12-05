# atlassian/atlassian-mcp-server

⭐ 1,204 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/atlassian/atlassian-mcp-server) · [官网](https://atlassian.com/platform/rovo-mcp) · 组织维护

**Atlassian 官方远程 MCP 服务器：让 AI 工具安全访问 Jira/Confluence 等**

Atlassian 官方提供的云托管 Model Context Protocol 服务器，将 Jira、Confluence、Jira Service Management、Bitbucket、Compass、Loom 及 Teamwork Graph 数据实时暴露给 MCP 兼容客户端。通过 OAuth 2.1 或 API token 认证，操作遵循用户现有访问控制；支持搜索摘要、自然语言创建/更新工作项、Loom 录音检索等工具，按产品与权限组组织，delete/manage 类工具默认关闭需管理员启用。提供 Cursor、VS Code、ChatGPT、Claude 等客户端一键安装链接及多种插件打包格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 云托管 MCP 服务器，OAuth 2.1 或 API token 认证，基于 Teamwork Graph
- 覆盖 Jira/Confluence/JSM/Bitbucket/Compass/Loom 等产品的读、写、搜索、删除工具
- 按需工具发现机制，连接时仅暴露常用 Primary 工具以节省客户端上下文
- 提供 Cursor/VS Code/ChatGPT/Claude 一键安装及多种插件打包格式（Agent Plugins、Claude Code、Gemini CLI 等）

## 适用场景

- 在 IDE 或 AI 工具中直接搜索、摘要 Jira 与 Confluence 内容
- 用自然语言创建和更新工作项或页面
- 从会议纪要或规格文档自动生成 Jira 工作项
- 在编码工作流中引用 issue 并记录工时

## 场景标签

 · 领域:开发者工具/项目管理集成

## 证据(README 行号)

> L5:  The official Model Context Protocol (MCP) server for Atlassian: a cloud-hosted bridge that gives your AI tools secu
> L30: The **official Atlassian MCP Server** is a cloud-based bridge between your Atlassian Cloud site and compatible exte
> L118: The Atlassian MCP Server also supports any **local MCP-compatible client** that can run on `localhost` and connect

## 星数曲线

```mermaid
xychart-beta
    title "atlassian/atlassian-mcp-server 星数(近 23 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 1113 --> 1212
    line [1139, 1121, 1150, 1153, 1154, 1155, 1162, 1163, 1165, 1168, 1173, 1176, 1181, 1184, 1185, 1186, 1191, 1194, 1195, 1198, 1201, 1204, 1204]
```

2026-11-02 1,139 → 2026-12-05 1,204（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `530ababe2e95` · [字段定义](../../DATASET.md)*
