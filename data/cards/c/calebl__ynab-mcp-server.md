# calebl/ynab-mcp-server

⭐ 177 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/calebl/ynab-mcp-server) · [官网](https://www.npmjs.com/package/ynab-mcp-server) · 个人维护

**让 AI 助手通过 MCP 读取并分析 YNAB 预算数据的自托管服务器**

独立的开源 MCP 服务器，把 YNAB 预算数据暴露给支持 MCP 的 AI 助手（Claude、ChatGPT、Gemini、Cursor、VS Code 等），在代码中计算余额预测、历史循环扣费识别、按类别的支出趋势与年度回顾。默认只读，须显式设置 YNAB_READ_ONLY=false 才启用 15 个写入工具；YNAB 令牌仅发送至 YNAB API，不返回给模型。通过 npx 运行，也可部署为自己的 Cloudflare Worker；附带 --sample 模拟预算，无需 YNAB 账户即可试用。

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

- 默认只读：写入工具在未显式开启前不提供给助手
- 内置余额预测、循环扣费检测、年度回顾等报表工具
- --sample 内置约 13 个月模拟预算数据，无需 YNAB 账户
- 支持 Claude Code 插件与 Claude Desktop 扩展（.mcpb）两种安装形态

## 适用场景

- 用自然语言查询本月超支类别与可用余额
- 让助手找出订阅与账单并计算年度总支出
- 预测未来 30 天支票账户余额是否低于阈值
- 无 YNAB 账户时用模拟预算试用 MCP 流程

## 场景标签

 · 领域:个人理财/AI 工具接入

## 证据(README 行号)

> L1: # YNAB MCP Server
> L3: **Ask Claude, ChatGPT, Gemini or another AI assistant that speaks MCP about your YNAB budget in plain English, and l
> L5: **Read-only by default.** It can't change your budget unless you set `YNAB_READ_ONLY=false`: until then, the 15 tool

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ca332baa5e45` · [字段定义](../../DATASET.md)*
