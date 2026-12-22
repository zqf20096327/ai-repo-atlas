# takiAA/twitter-scraper-mcp

⭐ 23 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/takiAA/twitter-scraper-mcp) · 个人维护 · 中文 README

**让 MCP agent 检索 X/Twitter 数据的本地 server**

基于 Node 与 twscrape 的 MCP stdio server，向 agent 提供 27 个工具：搜索推文、读取用户时间线、会话线程、用户资料、列表/社区内容，以及显式开启的纯文本发帖与删除。会话 cookie 存于本地 SQLite，读与写均不需开发者 API key；公开单条推文走 oEmbed 免登录。写操作默认关闭、不自动重试。README 声明 1.1.0 未发布，部分工具未经验证，仓库目前仅支持源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 27 个工具覆盖搜索、时间线、线程、资料、列表与社区
- 会话 cookie 存本地 SQLite，读取无需开发者 API key
- 写操作默认关闭，需显式开启且不自动重试
- 提供 nextToken 分页与结构化 MCP 输出

## 适用场景

- 让 agent 检索并汇总 X 上的最新讨论
- 读取指定用户的近期推文与线程做研究
- 经授权后由 agent 代发或删除纯文本推文

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L13: Connect an MCP agent to X search, recent user posts, conversations and profiles through twscrape. Keep your session
> L79: Start `node` directly so npm banners do not enter the protocol stream. No HTTP port or background daemon is needed.

## 星数曲线

```mermaid
xychart-beta
    title "takiAA/twitter-scraper-mcp 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-16", "2026-12-20", "2026-12-22"]
    y-axis "stars" 22 --> 28
    line [27, 26, 23, 23]
```

2026-11-23 27 → 2026-12-22 23（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fe7f1562ccf7` · [字段定义](../../DATASET.md)*
