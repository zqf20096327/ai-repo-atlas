# Octen-Team/octen-mcp

⭐ 24 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Octen-Team/octen-mcp) · [官网](https://docs.octen.ai/integrations/octen-mcp-server) · 组织维护

**给 Claude/Cursor 等 MCP 客户端接入实时网页搜索与抽取的服务**

为 Octen 搜索 API 提供的 MCP server，可接入 Claude Code、Cursor、VS Code、Windsurf 等任意 MCP 客户端。提供 search、premier_search、news_search、broad_search、extract、image_search、video_search 等 11 个搜索/读取工具和 10 个监控管理工具；extract 除正文外返回 category、page_structure、highlights 字段，供 agent 在读取全文前过滤页面。支持托管端点（OAuth 或 API key）与本地 npx 运行两种方式，按调用计费并有月度订阅计划。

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

- 11 个搜索/读取工具 + 10 个监控工具，经 MCP 协议暴露
- extract 返回 category/page_structure/highlights，减少无效页面消耗 token
- 支持托管端点 OAuth 登录与本地 npx 两种接入方式
- ?tools/?toolsets/?read_only 参数可限制加载的工具集以节省上下文

## 适用场景

- 让 Claude Code/Cursor 里的 agent 搜索实时网页并抽取干净内容
- 对特定页面或主题设置监控并按变更计费运行
- 为多来源研究流程组合搜索、新闻与图片/视频检索工具

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: octen-mcp MCP server
> L9: MCP server for **Octen**. Plug it into Claude, Cursor, VS Code, Windsurf, or any MCP client to give your agent live 
> L85: |**Hosted (recommended)**|`https://mcp.octen.ai/mcp`|Nothing to install or update. Works with any client that speak

## 星数曲线

```mermaid
xychart-beta
    title "Octen-Team/octen-mcp 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-27 24 → 2026-12-26 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `42a1eb648c54` · [字段定义](../../DATASET.md)*
