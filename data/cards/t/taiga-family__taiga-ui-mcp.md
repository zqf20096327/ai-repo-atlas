# taiga-family/taiga-ui-mcp

⭐ 17 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/taiga-family/taiga-ui-mcp) · [官网](https://www.npmjs.com/package/@taiga-ui/mcp) · 组织维护

**为 AI 助手提供 Taiga UI 文档检索与代码示例的 MCP 服务器**

面向使用 Taiga UI 组件库的开发者的 MCP 服务器：将文档加载到上下文中，提供四个工具——get_overview（导入映射、常见错误清单）、get_list_components（模糊检索组件）、get_component_example（完整代码示例）、get_migration_guide（版本迁移指南）。支持 stdio 与 Streamable HTTP 两种传输模式，init 命令可向 Claude/Cursor/VS Code/Windsurf 等客户端写入配置，HTTP 模式提供健康探针并以非 root 用户运行于 Docker。要求 Node.js 20.10+ 与任一 MCP 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个 MCP 工具覆盖文档概览、组件检索、代码示例与迁移指南
- init/remove 命令管理 6 种客户端的本地配置写入与删除
- 支持 stdio 与 Streamable HTTP 传输，含 /health、/ready 探针
- 文档版本可在 v5 与 v4 之间切换，支持自定义 SOURCE_URL

## 适用场景

- 在 IDE 中让 AI 助手按 Taiga UI 文档生成组件代码
- 查询 Taiga UI 大版本升级的迁移步骤与常见问题
- 远程部署文档服务供多个 AI 客户端接入

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L8: A Model Context Protocol (MCP) server that provides AI assistants with comprehensive access to
> L15: - **Four MCP tools**. Get structured overview with `get_overview`, discover with `get_list_components`, fetch examp
> L82: The server can run as a stateless Streamable HTTP endpoint — useful for remote clients and AI Tools Hub registratio

## 星数曲线

```mermaid
xychart-beta
    title "taiga-family/taiga-ui-mcp 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-30 17 → 2026-12-29 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f16612784203` · [字段定义](../../DATASET.md)*
