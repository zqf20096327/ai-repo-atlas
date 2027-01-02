# Samxel/geizhals-mcp

⭐ 15 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Samxel/geizhals-mcp) · 个人维护

**让 AI 查询 Geizhals 比价数据的 MCP 服务器**

一个 MCP 服务器，包装 Geizhals 移动端 API（api.geizhals.net/gh/v9），向 AI 客户端暴露商品搜索、最优价、价格历史、用户评分、促销降价、类目浏览与规格过滤、多商品对比、二手广告匹配及邮件降价提醒等工具。运行方式为 stdio 或本地 HTTP，可经 cloudflared 隧道供 claude.ai 与移动端使用；除 create_price_alarm 外所有工具为只读。使用 uv 或 Python 3.10+ 运行，支持 Claude Code/Claude Desktop/Codex/Cursor/VS Code 等客户端配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 搜索、比价、价格历史、评分、促销、类目树与规格过滤共 10 个 MCP 工具
- 支持 stdio 与本地 HTTP 两种运行模式，可经 cloudflared 供 claude.ai 与移动端接入
- 二手广告标题匹配 Geizhals 商品并给出置信度
- 可在聊天中直接设置 Geizhals 邮件降价提醒，无需账号

## 适用场景

- 让 AI 助手回答某商品当前最低价与最便宜店铺
- 在对话中查看价格历史并判断现在是否值得入手
- 按类目与规格过滤生成对比清单
- 追踪当前降价并设置降价邮件提醒

## 场景标签

 · 领域:电商比价/AI 工具集成

## 证据(README 行号)

> L5: An MCP server that lets an AI search Geizhals price
> L7: It wraps the Geizhals mobile app's API (`api.geizhals.net/gh/v9`) and returns the
> L62: claude mcp add --scope user geizhals -- uvx --from https://github.com/Samxel/geizhals-mcp/archive/main.zip geizhals

## 星数曲线

```mermaid
xychart-beta
    title "Samxel/geizhals-mcp 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-23", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 16
    line [10, 11, 12, 14, 15, 15]
```

2026-12-04 10 → 2027-01-02 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7ebbb211c9e1` · [字段定义](../../DATASET.md)*
