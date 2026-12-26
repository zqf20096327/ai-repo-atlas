# aashari/mcp-server-atlassian-jira

⭐ 79 · TypeScript · 推送 2026-12-24 · [GitHub](https://github.com/aashari/mcp-server-atlassian-jira) · 个人维护

**把 Jira 项目与 issue 接入 AI 助手的 MCP 服务器**

Node.js/TypeScript 编写的 MCP 服务器，为支持 MCP 的 AI 助手（如 Claude Desktop、Cursor）提供访问 Atlassian Jira Cloud 的工具：通过 5 个通用 HTTP 方法工具（jira_get/post/put/patch/delete）调用任意 Jira REST API 端点，覆盖项目查询、JQL issue 搜索、评论、工时等操作。默认输出 TOON 格式以减少 token 消耗，支持 JMESPath 过滤与大响应自动截断，附带同功能的 CLI。仅支持 Jira Cloud，需要 API token 凭据，本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个通用 HTTP 方法工具可访问任意 Jira REST API 端点
- 默认 TOON 输出格式，README 声称较 JSON 减少 30-60% token 用量
- 支持 JMESPath 过滤、大响应自动截断并保存原始响应
- 同时提供 MCP 服务器与镜像功能的 CLI

## 适用场景

- 用自然语言查询和管理 Jira 项目与 issue
- 让 AI 助手按 JQL 跨项目搜索 bug 与任务
- 通过对话为 issue 添加评论、执行状态流转
- 在终端直接用 CLI 调用 Jira API

## 场景标签

 · 领域:开发者工具/项目管理集成

## 证据(README 行号)

> L86: This MCP server provides 5 generic tools that can access any Jira API endpoint:
> L272: Any AI assistant that supports the Model Context Protocol (MCP):
> L309: - **Node.js**: 18.0.0 or higher

## 星数曲线

```mermaid
xychart-beta
    title "aashari/mcp-server-atlassian-jira 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 78 --> 80
    line [79, 79]
```

2026-11-27 79 → 2026-12-26 79（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4f7f4dfd2688` · [字段定义](../../DATASET.md)*
