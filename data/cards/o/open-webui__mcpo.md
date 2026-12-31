# open-webui/mcpo

⭐ 4,454 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/open-webui/mcpo) · [官网](https://docs.openwebui.com/features/plugin/tools/openapi-servers/mcp) · 组织维护

**MCP 转 OpenAPI 代理服务器：让 MCP 工具以 HTTP API 暴露**

mcpo 接收任意 MCP 服务器并把它承载的工具转换为标准 OpenAPI HTTP 服务，每个工具有独立端点、OpenAPI schema 与 /docs 交互文档，支持 API key 鉴权。默认代理本地 stdio MCP 服务器，也支持 SSE 与 Streamable HTTP 远程服务器；可通过 Claude Desktop 格式配置文件聚合多个 MCP 服务器并热重载，支持 OAuth 2.1 动态客户端注册、反向代理子路径与 HTTPS。提供 uvx/pip 与 Docker 部署，并可作为工具服务器接入 Open WebUI。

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

- 将任意 MCP 服务器的工具转为带 /docs 文档的 OpenAPI HTTP 端点
- 支持 stdio、SSE、Streamable HTTP 三类 MCP 服务器
- Claude Desktop 格式配置文件聚合多服务器并支持热重载
- OAuth 2.1 动态客户端注册与 API key 鉴权

## 适用场景

- 让浏览器或远程机器上的应用调用本地 stdio MCP 服务器
- 将 MCP 工具接入只支持 OpenAPI 的客户端
- 通过一个配置文件和端口统一暴露多个 MCP 服务器

## 场景标签

 · 领域:LLM 基础设施/MCP 工具接入

## 证据(README 行号)

> L3:  mcpo is an MCP-to-OpenAPI proxy. It takes any MCP server and serves its tools as a standard OpenAPI HTTP server, wi
> L15: Most MCP servers talk over stdio and run as a local process. An app in the browser or on another machine cannot rea

## 星数曲线

```mermaid
xychart-beta
    title "open-webui/mcpo 星数(近 19 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 4431 --> 4456
    line [4433, 4434, 4436, 4437, 4439, 4440, 4442, 4444, 4445, 4448, 4447, 4448, 4449, 4448, 4449, 4450, 4451, 4452, 4454]
```

2026-12-01 4,433 → 2026-12-31 4,454（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `726fb8837a37` · [字段定义](../../DATASET.md)*
