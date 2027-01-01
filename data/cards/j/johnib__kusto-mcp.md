# johnib/kusto-mcp

⭐ 10 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/johnib/kusto-mcp) · 个人维护

**连接 AI 助手与 Azure Data Explorer 的 MCP 服务器**

一个 MCP 服务器，为 AI 助手提供连接 Azure Data Explorer 集群、浏览表结构、执行 KQL 查询等工具，并对结果做大小限制与格式化以适配 AI 上下文窗口。通过 npx 以 npm 包分发，提供 Claude Code、GitHub Copilot CLI、VS Code、Cline、Cursor、Claude Desktop 的配置方式；认证默认走 DefaultAzureCredential 凭据链，开发者机器上通常为 az login。匿名使用遥测始终开启，可用标准环境变量重定向到自有 OTLP 端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供连接集群、浏览表结构、执行 KQL 查询的 MCP 工具
- 结果自动格式化并限制大小以适配 AI 上下文窗口
- DefaultAzureCredential 凭据链认证，支持服务主体/托管标识/Azure CLI
- 内置 report-issue 工具生成预填写的 GitHub issue 链接

## 适用场景

- 让 AI 助手用自然语言查询 Azure Data Explorer 遥测数据
- 排查安全事件或分析业务指标而无需手写 KQL
- 为团队配置各主流 MCP 客户端访问 Kusto 集群

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L1: # 🔍 Kusto MCP Server
> L8: **Turn your AI assistant into a data analyst in 2 minutes.**
> L10: Connect Cline, Cursor, Claude Desktop, or any AI tool to Azure Data Explorer. Ask questions in plain English, get i
> L161: - Initialize connections to Azure Data Explorer clusters

## 星数曲线

```mermaid
xychart-beta
    title "johnib/kusto-mcp 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-28 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a47ad87adf6d` · [字段定义](../../DATASET.md)*
