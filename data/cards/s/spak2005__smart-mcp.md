# spak2005/smart-mcp

⭐ 14 · Python · MIT · 推送 2026-05-06 · [GitHub](https://github.com/spak2005/smart-mcp) · [官网](https://pypi.org/project/smartmcp-router/) · 个人维护

**给 MCP 客户端做语义工具路由，减少上下文占用**

一个代理 MCP 服务器，位于 AI 客户端与上游 MCP 服务器之间：启动时收集全部工具 schema，用 sentence-transformers 嵌入构建 FAISS 索引，对 AI 只暴露 search_tools 与 call_discovered_tool 两个固定工具。AI 用自然语言查询发现工具，再由代理转发调用到正确上游。两阶段流程下上下文内工具数固定为 2，作者给出从约 66,000 token 降至约 1,600 token 的实测数据；对忽略 tools/list_changed 通知的客户端仍可工作。通过 pip/pipx 安装，配置格式与 Claude Desktop/Cursor 相同。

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

- FAISS 嵌入索引 + 语义搜索发现上游 MCP 工具
- 固定两工具表面（search_tools/call_discovered_tool），调用复杂度不随工具数增长
- 搜索结果内含完整 input_schema，无需刷新工具列表
- 上游服务器连接失败时继续以可用服务器运行

## 适用场景

- 接了多个 MCP 服务器、工具数量多导致上下文膨胀的客户端配置
- 使用不响应工具列表变更通知的客户端时统一接入上游工具
- 为自研 agent 提供一个 stdio MCP 入口管理全部上游服务器

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L11: **Intelligent MCP tool routing that reduces context bloat by serving only the tools your AI actually needs.**
> L25: smartmcp is a proxy MCP server that sits between your AI client and your upstream MCP servers. It indexes all avail
> L41: 1. On startup, smartmcp connects to all your configured MCP servers, collects every tool schema, and builds a FAISS

## 星数曲线

```mermaid
xychart-beta
    title "spak2005/smart-mcp 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-18 14 → 2026-12-20 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `34fbc36ab228` · [字段定义](../../DATASET.md)*
