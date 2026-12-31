# johnpapa/mcp-starwars

⭐ 10 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/johnpapa/mcp-starwars) · [官网](https://johnpapa.github.io/mcp-starwars/) · 个人维护

**面向 SWAPI 的 MCP 服务器，演示 agent 通过工具调用访问 API**

为 SWAPI（Star Wars API）提供的 MCP 服务器，目标是演示 MCP server 如何与 API 交互。提供角色、星球、电影、种族、载具、星舰的列表检索与按 ID 查询工具，支持搜索、自动分页与 30-60 分钟内置缓存，另有清缓存与缓存命中率工具。数据来自无需 key 的 swapi.dev。支持 Claude Code、Claude Desktop、GitHub Copilot（VS Code/CLI）等 MCP host，通过 npx 启动；提供在线演示（无 AI 模型，手动选工具）与 Docker 构建，要求 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13+ 个工具：六类实体列表/按 ID 查询、缓存管理、最小工具示例
- 自动分页与 30-60 分钟内置缓存，含命中率统计
- 支持 Claude Code/Desktop、GitHub Copilot 等 MCP host 接入
- 提供无 AI 模型的网页演示，直接调用真实 MCP 客户端

## 适用场景

- 学习 MCP server 如何通过工具调用与 API 交互
- 在 Claude/Copilot 中查询 Star Wars 数据
- 作为编写自有 MCP 服务器的参考模板

## 场景标签

 · 领域:AI 生态/开发者工具

## 证据(README 行号)

> L15: An MCP server for SWAPI, the Star Wars API. _The main goal of the project is to show how an MCP server can be used 
> L61: You need Node.js 20 or later. Your MCP host starts the server for you with `npx`.

## 星数曲线

```mermaid
xychart-beta
    title "johnpapa/mcp-starwars 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `07374e74dfd1` · [字段定义](../../DATASET.md)*
