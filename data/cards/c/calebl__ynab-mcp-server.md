# calebl/ynab-mcp-server

⭐ 177 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/calebl/ynab-mcp-server) · [官网](https://www.npmjs.com/package/ynab-mcp-server) · 个人维护

**自托管 MCP 服务器：让 AI 助手用自然语言查询与操作 YNAB 预算**

独立开源的 YNAB MCP 服务器，运行在用户自己的机器（npx）、容器或 Cloudflare Worker 上，向 MCP 客户端暴露预算查询工具：分类支出月度趋势、现金流、基于定期交易的余额预测、从历史中检测订阅与定期扣款、年度回顾，外加五个预制检查项。默认只读，需设 YNAB_READ_ONLY=false 才开放 15 个写入工具；YNAB token 仅发往 api.ynab.com，不回传给模型。支持 --sample 内置模拟预算，无需 YNAB 账号即可试用。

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

- 默认只读：写入工具在 YNAB_READ_ONLY=false 前不向助手提供
- 内置余额预测、定期扣款检测、年度回顾等 YNAB 官方服务器工具列表未列的报告
- --sample 模式用内置模拟预算运行，不发送数据到 YNAB
- 不绑定单一 AI 厂商：任何支持本地 stdio MCP 的客户端均可接入

## 适用场景

- 用 Claude Desktop / Claude Code 直接对话查询个人预算与订阅开销
- 让助手在确认后执行转账、记账等预算修改操作
- 无 YNAB 账号时用模拟数据体验 MCP 预算问答
- 通过自部署 Cloudflare Worker 在 claude.ai 或 ChatGPT 网页端远程使用

## 场景标签

`AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L1: # YNAB MCP Server
> L3: **Ask Claude, ChatGPT, Gemini or another AI assistant that speaks MCP about your YNAB budget in plain English, and l
> L231: - **Any MCP client.** Claude Desktop, Claude Code, Cursor, VS Code or any

## 星数曲线

```mermaid
xychart-beta
    title "calebl/ynab-mcp-server 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 173 --> 179
    line [174, 175, 176, 177, 178, 177, 177]
```

2026-12-16 174 → 2027-01-02 177（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `51477ebc53dc` · [字段定义](../../DATASET.md)*
