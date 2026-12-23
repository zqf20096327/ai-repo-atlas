# MicrosoftDocs/mcp

⭐ 2,063 · TypeScript · CC-BY-4.0 · 推送 2026-12-17 · [GitHub](https://github.com/MicrosoftDocs/mcp) · [官网](https://learn.microsoft.com) · 组织维护

**让 AI 助手实时检索微软官方文档的 MCP 服务器与 CLI**

微软官方提供的远程 MCP 服务器（https://learn.microsoft.com/api/mcp），为支持 Model Context Protocol 的 IDE、agent 或工具提供微软官方文档访问，无需 API key 或登录。提供三个工具：文档语义搜索、文档页面转 markdown 读取、微软/Azure 代码示例搜索；附带 @microsoft/learn-cli npm 包可在终端执行相同操作，并可向 GitHub Copilot、Claude Code、Codex 安装 CLI-first skill。实验特性含 OpenAI 兼容端点与 maxTokenBudget 令牌预算控制。内容仅限微软一方官方文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个 MCP 工具：microsoft_docs_search / microsoft_docs_fetch / microsoft_code_sample_search
- 无需 API key、无需登录的远程 MCP 端点
- @microsoft/learn-cli 提供终端访问与 --json 结构化输出
- 实验性 OpenAI 兼容端点与 maxTokenBudget 令牌预算参数

## 适用场景

- 让编码助手查询 Azure CLI 命令与官方代码示例
- 查询微软产品在特定区域/版本的可用性
- 为 agent 安装微软技术相关的 Agent Skills

## 场景标签

`语义搜索` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L34: ## 🌐 The Microsoft Learn MCP Server Endpoint
> L36: The Microsoft Learn MCP Server is accessible to any IDE, agent, or tool that supports the Model Context Protocol (M
> L81: |`microsoft_docs_search`|Performs semantic search against Microsoft official technical documentation|`query` (strin

## 星数曲线

```mermaid
xychart-beta
    title "MicrosoftDocs/mcp 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1996 --> 2069
    line [2002, 2003, 2006, 2008, 2015, 2018, 2020, 2025, 2029, 2032, 2033, 2034, 2035, 2037, 2042, 2043, 2045, 2047, 2048, 2052, 2054, 2056, 2058, 2063, 2063]
```

2026-11-24 2,002 → 2026-12-23 2,063（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fc76ede5af2d` · [字段定义](../../DATASET.md)*
