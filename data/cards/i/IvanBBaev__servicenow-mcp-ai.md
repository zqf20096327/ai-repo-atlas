# IvanBBaev/servicenow-mcp-ai

⭐ 14 · JavaScript · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/IvanBBaev/servicenow-mcp-ai) · [官网](https://ivanbbaev.github.io/servicenow-mcp-ai/) · 个人维护

**面向 MCP 客户端的 ServiceNow 服务器：安全写入、溯源与漂移检查**

一个 MCP server，通过 ServiceNow REST API 将 Claude Desktop、Claude Code、VS Code Copilot Chat、Cursor 等 MCP 客户端接入 ServiceNow 实例。写操作先返回预览，破坏性操作需一次性 plan token，记录写入进入本地日志并可回滚；同时提供 find usages、保存链路追踪、实例间 drift 对比等代码级智能。100 个工具分 28 个包，默认加载 20 个，可用 SN_TOOL_PACKAGES 调整。支持 Basic/OAuth 2.0、表允许/拒绝列表与全局只读模式。需要 Node.js 22.12+，通过 npx 运行或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写操作预览 + 一次性 plan token + 日志回滚的安全写入流程
- find usages、保存时执行链追踪、实例间 drift 检查
- 100 个工具分 28 个工具包，按需加载以控制 token 占用
- 支持 Table/Aggregate/Attachment/Import Set/Batch/CMDB/Catalog/Change/Knowledge 等 API

## 适用场景

- 在 Claude Code 或 Cursor 中用自然语言操作 ServiceNow 工单与 CMDB
- 写操作前预览变更并通过日志回滚误操作
- 对比 dev 与 prod 实例配置漂移并在 CI 中拦截高风险部署
- 追踪某字段被哪些脚本、业务规则、ACL 引用

## 场景标签

 · 领域:ITSM/开发者工具集成

## 证据(README 行号)

> L10: **Safe AI writes for ServiceNow.** An MCP server that connects any MCP client — Claude Desktop, Claude Code, VS Cod
> L13: 100 tools in 28 packages: 20 load by default and SN_TOOL_PACKAGES adds the rest, so the tool list stays small in to
> L15: Its tools cover the Table, Aggregate, Attachment, Import Set, Batch and CMDB APIs,

## 星数曲线

```mermaid
xychart-beta
    title "IvanBBaev/servicenow-mcp-ai 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-02 13 → 2026-12-31 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `2e16673393d7` · [字段定义](../../DATASET.md)*
