# KallistoX/mcp-unifi-applications

⭐ 42 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/KallistoX/mcp-unifi-applications) · [官网](https://pypi.org/project/mcp-unifi-applications/) · 个人维护

**供 AI agent 查询 UniFi 官方 API 文档的 MCP server**

将 Ubiquiti 官方 UniFi API 文档（Network、Protect、Site Manager、InnerSpace、Mobility、Carrier Fabric 六个应用）打包进 Python 包，通过 MCP 协议向 AI agent 提供 10 个工具：模糊检索端点、查看端点 schema、按字段下钻 schema 子树、获取 5 种语言的代码示例与响应样例等。只读、无需控制器凭据，文档随包内置，另有每周自动抓取新版本的工作流。安装依赖 uv，支持 Claude Code、Claude Desktop 及任意支持 mcpServers 配置的客户端。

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

- 10 个 MCP 工具：端点模糊搜索、schema 按字段子树下钻、5 种语言代码示例
- 只读且免凭据，不连接控制器，文档随包内置无需 API key
- 覆盖 Ubiquiti 发布 API 文档的全部 6 个应用，每周自动更新抓取
- get_field_schema 只返回回答问题的 schema 子树而非完整 70 KB schema

## 适用场景

- 让 AI agent 在不加载全部文档的情况下查询 UniFi API 用法
- 为 UniFi API 生成指定语言（Go/Node/Python/curl/Ansible）的请求示例
- 与控制网络的 control-plane 类 MCP server 配合使用

## 场景标签

 · 领域:开发者工具/API 文档基础设施

## 证据(README 行号)

> L8: An MCP server that makes the official UniFi API documentation
> L13: It is **read-only and credential-free**. It serves documentation and never talks to
> L107: |`search_endpoints`|Fuzzy search by name, path, method or description|

## 星数曲线

```mermaid
xychart-beta
    title "KallistoX/mcp-unifi-applications 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-26", "2026-12-04", "2026-12-09"]
    y-axis "stars" 39 --> 43
    line [40, 41, 42, 42]
```

2026-11-10 40 → 2026-12-09 42（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `114d3d4f7358` · [字段定义](../../DATASET.md)*
