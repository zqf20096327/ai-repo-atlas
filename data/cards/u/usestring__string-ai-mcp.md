# usestring/string-ai-mcp

⭐ 17 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/usestring/string-ai-mcp) · 组织维护

**给 MCP 客户端提供网页搜索抓取的 MCP 服务器**

String AI Web Access API 的官方 Model Context Protocol 服务器，提供网页搜索、URL 抓取、浏览器交互（点击/输入/滚动）、向 URL 发送请求、站点爬取与站点集成等工具，结果以 Markdown 或 JSON 返回。提供托管端点（免账号即可用有限工具）与 npm 包本地运行两种方式，兼容 VS Code、Cursor、Windsurf、Claude Desktop 等 MCP 客户端；部分工具按账户计费。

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

- 提供 fetch/search/interact/sitemap 等十余个 MCP 工具
- 托管端点无需账号与 API key 即可使用基础工具
- 支持本地 npm 包以 stdio 方式运行
- 站点集成返回带类型的结构化数据行

## 适用场景

- 让 MCP 客户端中的 AI 检索并读取网页内容
- 在对话中抓取整站 URL 列表
- 通过浏览器操作读取需交互的页面

## 场景标签

`网页抓取` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: The official Model Context Protocol (MCP) server for
> L8: MCP-compatible client — VS Code, Cursor, Windsurf, Claude Desktop, and more.

## 星数曲线

```mermaid
xychart-beta
    title "usestring/string-ai-mcp 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-18", "2026-12-21", "2026-12-30"]
    y-axis "stars" 12 --> 18
    line [13, 14, 16, 17, 17]
```

2026-12-01 13 → 2026-12-30 17（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `971c77bb35a0` · [字段定义](../../DATASET.md)*
