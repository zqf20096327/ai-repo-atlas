# Octen-Team/octen-mcp

⭐ 24 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Octen-Team/octen-mcp) · [官网](https://docs.octen.ai/integrations/octen-mcp-server) · 组织维护

**给 MCP 客户端提供实时网页搜索与内容提取的服务器**

面向 Claude Code、Cursor 等任意 MCP 客户端的 MCP server，提供十一个搜索/读取工具（search、premier_search、news_search、broad_search、extract、image/video/place/business/design 搜索）与十个监控管理工具。支持托管端点与本地 npx 两种连接方式，凭 API key 或 OAuth 登录，可用查询参数裁剪加载的工具集与输出格式。按调用计费，另有包月 Search Plan，新账户附赠初始额度。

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

- 11 个搜索/读取工具：网页、新闻、图片、视频、地点、企业/人物、多角度拆解搜索
- extract 返回 category/page_structure/highlights，供 agent 过滤无关页面
- 托管端点与本地 npx 两种连接方式，支持 OAuth 登录
- ?tools/?toolsets 参数可裁剪加载的工具以节省上下文

## 适用场景

- 让 Claude Code 或 Cursor 中的 agent 实时检索网页并提取内容
- 按域名、语言、时间过滤的联网搜索与研究
- 监控网页或主题变化并按计划运行任务

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9: MCP server for **Octen**. Plug it into Claude, Cursor, VS Code, Windsurf, or any MCP client to give your agent live 
> L85: |**Hosted (recommended)**|`https://mcp.octen.ai/mcp`|Nothing to install or update. Works with any client that speak
> L86: |**Local**|`npx -y octen-mcp`|Clients without remote support, air-gapped setups, or when you want the process on yo

## 星数曲线

```mermaid
xychart-beta
    title "Octen-Team/octen-mcp 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-23"]
    y-axis "stars" 23 --> 26
    line [25, 24, 24]
```

2026-11-24 25 → 2026-12-23 24（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `703d043e8173` · [字段定义](../../DATASET.md)*
