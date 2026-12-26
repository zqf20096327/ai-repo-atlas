# spakcity/smart-mcp

⭐ 14 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/spakcity/smart-mcp) · [官网](https://pypi.org/project/smartmcp-router/) · 个人维护

**MCP 工具语义路由代理：为 AI 客户端按需筛选上游工具**

作为代理 MCP 服务器插入 AI 客户端与上游 MCP 服务器之间：启动时连接所有配置的上游服务器，用 sentence-transformers 嵌入和 FAISS 索引全部工具 schema，对客户端只暴露 search_tools 与 call_discovered_tool 两个固定工具。AI 先以自然语言查询语义检索相关工具，再按返回的 input_schema 构造参数并经代理转发调用。作者示例场景中每请求上下文从约 66,000 token 降至约 1,600 token。固定工具面使其兼容不刷新 tools/list 的客户端。通过 pip/pipx 安装，需 Python 3.10+。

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

- FAISS + sentence-transformers 语义索引上游 MCP 工具
- 固定两工具接口（search_tools/call_discovered_tool），兼容不监听 tools/list_changed 的客户端
- 搜索结果内含完整上游 input_schema，参数构造无需再拉取工具列表
- 上游服务器部分失联时继续以可用服务器运行

## 适用场景

- 配置了大量 MCP 服务器与工具时压缩每次请求的上下文占用
- 为不刷新工具列表的 MCP 客户端提供稳定的工具接入层
- 让 AI 用自然语言搜索并调用合适的上游工具

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L25: smartmcp is a proxy MCP server that sits between your AI client and your upstream MCP servers. It indexes all avail
> L41: 1. On startup, smartmcp connects to all your configured MCP servers, collects every tool schema, and builds a FAISS
> L143: - **Works with any MCP server**: If it speaks MCP over stdio, smartmcp can proxy it.

## 星数曲线

```mermaid
xychart-beta
    title "spakcity/smart-mcp 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-21 14 → 2026-12-26 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5872fe7d80bf` · [字段定义](../../DATASET.md)*
