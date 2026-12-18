# calebl/ynab-mcp-server

⭐ 176 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/calebl/ynab-mcp-server) · [官网](https://www.npmjs.com/package/ynab-mcp-server) · 个人维护

**YNAB 预算的自托管 MCP 服务器：让 AI 助手查询与操作个人预算**

独立开源的 YNAB MCP 服务器，用户自托管，供 Claude Code、Claude Desktop、ChatGPT、Gemini、Cursor、VS Code 等 MCP 客户端以自然语言查询预算。内置 6 类报表工具：按类别/收款方支出、现金流、余额预测、周期性扣款识别、年度回顾。默认只读，需设 YNAB_READ_ONLY=false 才开放 15 个写工具；令牌仅发送至 YNAB API，不回传给模型。需 Node.js 22/24+，可用 npx、Cloudflare Worker 或 .mcpb 扩展运行，--sample 模式无需 YNAB 账户。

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

- 默认只读，写工具在未显式开启时不提供给助手
- 内置余额预测、周期扣款识别、年度回顾等 6 个报表工具
- --sample 内置约 13 个月虚构预算，无需 YNAB 账户试用
- 同时提供 Claude Code 插件 marketplace 与 .mcpb 桌面扩展安装方式

## 适用场景

- 用自然语言问 AI 助手本月超支类别、订阅账单和现金流
- 开启写模式后让助手代为移动预算金额或记交易
- 部署自己的 Cloudflare Worker 供 claude.ai/ChatGPT 网页端远程连接

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Ask Claude, ChatGPT, Gemini or another AI assistant that speaks MCP about your YNAB budget in plain English, and l
> L9: **Using YNAB with ChatGPT, Claude or Gemini?** YNAB runs its own hosted MCP server for those apps (does YNAB have an
> L222: - **Any MCP client.** Claude Desktop, Claude Code, Cursor, VS Code or any

## 星数曲线

```mermaid
xychart-beta
    title "calebl/ynab-mcp-server 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 173 --> 177
    line [174, 175, 176]
```

2026-12-16 174 → 2026-12-18 176（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `37f058e7f963` · [字段定义](../../DATASET.md)*
