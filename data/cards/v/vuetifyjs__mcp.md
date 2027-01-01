# vuetifyjs/mcp

⭐ 116 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/vuetifyjs/mcp) · 组织维护

**向 MCP 客户端与 IDE 提供 Vuetify 组件文档的 MCP 服务器**

实现 Model Context Protocol 的服务器，将 Vuetify 组件 API、安装指南、FAQ、发布说明及 v2→v3/v3→v4 升级工具暴露给 MCP 兼容客户端与 IDE。提供托管 HTTP 端点（含需 Vuetify One OAuth 的 /one）与本地 npx 运行方式，附交互式 CLI 自动配置 VS Code、Claude、Cursor、Trae、Windsurf，支持 stdio 与自托管 HTTP 传输及 API key 认证。开发需 Node.js，仓库用 pnpm 管理依赖。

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

- 提供 24 个工具：API 查询、文档检索、升级 playbook、@vuetify/v0 composable/组件文档
- 托管 HTTP 服务器与本地 npx 运行两种接入方式
- 交互式 CLI 自动检测并配置 5 种 IDE
- 支持 stdio 与 HTTP 传输，Bearer token / API key 两种认证头

## 适用场景

- 在 IDE 中让 AI 助手按正确的 props 生成 Vuetify 组件
- AI 辅助执行 Vuetify v2→v3 或 v3→v4 升级迁移
- 不离开 IDE 查询 Vuetify 安装指南与 FAQ

## 场景标签

`代码生成` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L8: Model Context Protocol (MCP) server providing Vuetify component information and documentation to any MCP-compatible 
> L14: This MCP server enables IDEs and other Model Context clients to assist with:
> L240: The Vuetify MCP server provides a comprehensive set of tools to enhance your development experience. These tools a

## 星数曲线

```mermaid
xychart-beta
    title "vuetifyjs/mcp 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-01"]
    y-axis "stars" 114 --> 117
    line [115, 116, 116]
```

2026-12-03 115 → 2027-01-01 116（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `785ed66dba02` · [字段定义](../../DATASET.md)*
