# atlassian/atlassian-mcp-server

⭐ 1,222 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/atlassian/atlassian-mcp-server) · [官网](https://atlassian.com/platform/rovo-mcp) · 组织维护

**Atlassian 官方远程 MCP 服务器：让 AI 工具安全访问 Jira/Confluence 等**

Atlassian 官方的 Model Context Protocol 服务器，以 Atlassian 云端托管形式运行（mcp.atlassian.com/v2/mcp），通过 OAuth 2.1 或 API token 认证，将 Jira、Confluence、Jira Service Management、Bitbucket、Compass、Loom 及 Teamwork Graph 数据接入 Claude、ChatGPT、Cursor、VS Code 等兼容客户端。工具按产品与权限组组织，采用按需发现机制减少上下文占用；支持 Agent Plugins、Claude Code、Cursor、Gemini 等多种插件打包格式，本地客户端可经 mcp-remote 代理（Node.js v18+）连接。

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

- 云端托管 MCP 服务器，OAuth 2.1 或 API token 双认证
- 覆盖 Jira/Confluence/JSM/Bitbucket/Compass/Loom/Teamwork Graph 的读写搜索工具
- 按需工具发现机制，避免一次性下发全部工具定义
- 多种插件打包格式：Agent Plugins/Claude Code/Cursor/Gemini CLI/MCP Registry

## 适用场景

- 在 IDE 里引用 Jira issue 并记录工时
- 用自然语言创建和更新 Jira 工作项或 Confluence 页面
- 从会议纪要自动生成工作项

## 场景标签

 · 领域:开发者工具/AI 工具集成

## 证据(README 行号)

> L5:  The official Model Context Protocol (MCP) server for Atlassian: a cloud-hosted bridge that gives your AI tools secu
> L30: The **official Atlassian MCP Server** is a cloud-based bridge between your Atlassian Cloud site and compatible exte

## 星数曲线

```mermaid
xychart-beta
    title "atlassian/atlassian-mcp-server 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1182 --> 1225
    line [1185, 1186, 1191, 1194, 1195, 1198, 1201, 1204, 1206, 1208, 1212, 1214, 1215, 1216, 1217, 1220, 1221, 1220, 1221, 1222]
```

2026-11-24 1,185 → 2026-12-23 1,222（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `15de06ea36e9` · [字段定义](../../DATASET.md)*
