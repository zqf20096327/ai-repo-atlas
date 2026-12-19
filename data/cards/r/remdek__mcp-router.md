# remdek/mcp-router

⭐ 35 · Python · 推送 2026-12-19 · [GitHub](https://github.com/remdek/mcp-router) · 个人维护

**MCP 代理路由：让 agent 按需搜索并调用大量 MCP 工具**

在共享主机上运行的 MCP 代理路由：注册多个下游 MCP 服务器（stdio/HTTP/SSE/WebSocket），将工具索引进 SQLite，暴露 search_tools、call_server_tool 等精简路由接口，agent 通过单一 URL 接入，无需在本地逐个安装 MCP。检索采用 BM25+向量混合搜索，带 30 分钟缓存回退；支持 Bearer 鉴权、严格白名单、调用策略、输出截断（超限结果落盘可读）。面向维护多 MCP 服务器的团队/运维与需要大量工具的 agent 构建者；README 明确说明它不是单一直连本地 MCP 的替代品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合搜索（BM25+向量）按需查找工具，避免全量加载上下文
- 单一 HTTP 端点代理多个下游 MCP 服务器，凭证留在路由主机
- 输出守卫：超限结果截断为 JSON 并落盘，可用 read_call_artifact 读取
- tool tax 估算工具定义 token 开销，支持 Anthropic count_tokens 精确统计

## 适用场景

- 在共享主机统一管理多个 MCP 服务器，给 Cursor/Claude Desktop 一个稳定 URL
- agent 需要几十个工具但不想在客户端配置每个服务器
- 公网暴露时通过 Bearer 鉴权与白名单控制可访问工具子集

## 场景标签

 · 领域:LLM 基础设施/MCP 工具路由

## 证据(README 行号)

> L7: MCP proxy with lazy tool loading and hybrid search. Clients connect by URL only — no local MCP install on the agent 
> L21: - exposes a small router surface (`search_tools`, `call_server_tool`, …) so agents find and call tools without load
> L44: |Index|SQLite + FTS5 (BM25) + sqlite-vec ANN (cosine fallback if sqlite-vec unavailable)|

## 星数曲线

```mermaid
xychart-beta
    title "remdek/mcp-router 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-16", "2026-12-19"]
    y-axis "stars" 30 --> 37
    line [31, 36, 35, 35]
```

2026-11-20 31 → 2026-12-19 35（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `641b0fcc737e` · [字段定义](../../DATASET.md)*
