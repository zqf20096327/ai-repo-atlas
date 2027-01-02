# Asem-D/arcgis-portal-mcp

⭐ 26 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Asem-D/arcgis-portal-mcp) · 个人维护

**让 AI 助手通过自然语言管理 ArcGIS 内容的 MCP 服务器**

一个 Model Context Protocol 服务器，向 AI 客户端暴露 81 个工具，覆盖 ArcGIS Enterprise Portal 与 ArcGIS Online 的内容搜索、图层描述与要素查询编辑、内容发布、用户/组/文件夹管理、门户管理与健康检查、损坏引用扫描与批量操作等。通过 .env 自动连接，支持 token、用户名密码、client_credentials 与 OAuth2 认证，提供只读模式、工具白名单与 JSONL 审计日志。经 pip 安装或 uvx 直接运行，配置到 Claude Desktop、Cursor 等 MCP 客户端使用。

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

- 81 个工具覆盖 ArcGIS Portal/ArcGIS Online 的搜索、编辑、发布与管理
- 支持只读模式、工具白名单与审计日志等安全控制
- 多种认证方式（token/密码/client_credentials/OAuth2）与 .env 自动连接
- 损坏引用扫描、内容清点与批量治理操作

## 适用场景

- 在 Claude Desktop 或 Cursor 中用自然语言查询和编辑门户要素
- 批量清理过期内容、扫描损坏的服务引用
- 管理员通过 AI 助手查看用量统计与门户日志

## 场景标签

 · 领域:GIS/MCP 工具

## 证据(README 行号)

> L5: A Model Context Protocol (MCP) server that gives AI assistants direct access to your ArcGIS content. Search, inspect
> L7: Works with Claude Desktop, Cursor, VS Code Copilot, and any MCP-compatible client.

## 星数曲线

```mermaid
xychart-beta
    title "Asem-D/arcgis-portal-mcp 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-22", "2027-01-02"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-12-04 25 → 2027-01-02 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `dc159c2ada77` · [字段定义](../../DATASET.md)*
