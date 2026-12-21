# Damecek/salesforce-mcp-lib

⭐ 19 · Apex · MIT · 推送 2026-10-29 · [GitHub](https://github.com/Damecek/salesforce-mcp-lib) · [官网](https://context7.com/damecek/salesforce-mcp-lib) · 个人维护

**将 MCP 客户端经 OAuth 与 stdio 桥接到 Salesforce 的代理与 Apex 框架**

由两个包组成：在 Salesforce org 内原生运行 MCP server 的 Apex 框架（支持 tools、resources、resource templates、prompts、completions），以及处理 OAuth 2.0 生命周期并把 stdio 转为 HTTPS 的 npm stdio 代理。代理在宿主不自行管理 Salesforce token 时使用，可被已持有 token 的消费者跳过。Apex 端无状态、无外部依赖，README 明确声明未完全符合 MCP 规范（如无按工具限流、不支持 SSE/订阅/批处理），并以功能矩阵逐项列出支持与不支持的能力及原因。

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

- Apex 框架在 Salesforce org 内运行 MCP server（tools/resources/prompts/completions）
- npm stdio 代理处理 OAuth 2.0 获取、缓存、刷新与 401 重认证
- 支持 client_credentials 与 Authorization Code + PKCE 两种认证流
- 功能矩阵逐项声明支持项与不支持项及 governor limit 原因

## 适用场景

- 让 Claude Code 等 MCP 宿主通过自然语言调用我 org 里的 Salesforce 数据
- 在 n8n 或云 agent 平台等已持有 Salesforce token 的场景直连 Apex 端点
- 在 Salesforce 里用 Apex 注册自定义 MCP 工具、资源与提示词

## 场景标签

 · 领域:AI 生态/MCP 基础设施

## 证据(README 行号)

> L6: Open-source bridge connecting AI agents to Salesforce via Model Context Protocol.
> L82: 1. **MCP Client** (Claude, ChatGPT, any MCP host) sends JSON-RPC 2.0 messages over **stdio**
> L83: 2. **npm proxy** authenticates via OAuth 2.0 (client credentials or per-user login), adds the MCP routing headers, 

## 星数曲线

```mermaid
xychart-beta
    title "Damecek/salesforce-mcp-lib 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-22 19 → 2026-12-21 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `874838cb32f1` · [字段定义](../../DATASET.md)*
