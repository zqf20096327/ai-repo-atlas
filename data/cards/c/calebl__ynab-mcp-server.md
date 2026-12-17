# calebl/ynab-mcp-server

⭐ 175 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/calebl/ynab-mcp-server) · [官网](https://www.npmjs.com/package/ynab-mcp-server) · 个人维护

**让 AI 助手用自然语言查询和管理 YNAB 预算的 MCP 服务器**

独立开源的 YNAB MCP 服务器，运行在用户本地（npx）或自有 Cloudflare Worker 上，向 Claude、ChatGPT、Cursor、VS Code 等 MCP 客户端暴露 30 个工具：8 个读取、6 个报表（分类/收款方支出趋势、现金流、余额预测、订阅与周期性扣费检测、年度回顾）、15 个写操作（默认关闭，需设 YNAB_READ_ONLY=false 才提供）以及 1 个可选的 AI 分类建议工具。内置 --sample 模拟预算可无账号试用；MIT 许可，token 只发往 YNAB API 不发给模型。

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

- 30 个 MCP 工具：读取、报表、写操作（默认只读，写工具不提供给助手）
- 内置代码计算的报表：余额预测、历史扣费中的周期性支出检测、年度回顾
- --sample 模拟预算无需 YNAB 账号即可试用，支持 Claude Code 插件与 Desktop 扩展安装
- 支持任意 MCP 客户端，可部署为自有 Cloudflare Worker 远程使用

## 适用场景

- 用自然语言向 Claude/ChatGPT 询问预算超支、订阅账单与现金流
- 在 AI 助手里预测支票账户未来 30 天是否会跌破某余额
- 需要写操作时关闭只读，让助手代为移动预算金额或记录交易

## 场景标签

 · 领域:个人理财/AI 工具集成

## 证据(README 行号)

> L3: **Ask Claude, or any AI assistant that speaks MCP, about your YNAB budget in plain English, and let it make changes 
> L7: **Using YNAB with ChatGPT, Claude or Gemini?** How to use YNAB with Claude, ChatGPT or another AI assistant shows ho

## 星数曲线

```mermaid
xychart-beta
    title "calebl/ynab-mcp-server 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 173 --> 176
    line [174, 175]
```

2026-12-16 174 → 2026-12-17 175（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `adeffdcebc9f` · [字段定义](../../DATASET.md)*
