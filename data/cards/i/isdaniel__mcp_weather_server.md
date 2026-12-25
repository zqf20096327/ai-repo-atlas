# isdaniel/mcp_weather_server

⭐ 61 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/isdaniel/mcp_weather_server) · 个人维护

**面向 MCP 客户端与 Web 应用的天气/空气质量/时区工具服务器**

基于 Model Context Protocol 的服务器，通过 Open-Meteo API 提供天气与空气质量查询、时区与时间转换共 8 个工具，无需 API key。支持 stdio（桌面客户端）、SSE 与 Streamable HTTP（Web 应用）三种传输模式，SSE/HTTP 模式需额外安装 starlette、uvicorn。可通过 pip、Smithery 安装，也提供 Docker 镜像部署；城市名仅支持英文。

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

- 8 个 MCP 工具：当前/时段天气、结构化天气 JSON、空气质量与时区转换
- 三种传输模式：stdio、SSE、Streamable HTTP（有状态/无状态可选）
- 使用免费开源的 Open-Meteo API，无需 API key
- 支持 pip、Smithery 安装与 Docker Hub 镜像部署

## 适用场景

- 让 Claude Desktop 等桌面 MCP 客户端查询城市天气与空气质量
- 为 Web 应用通过 SSE/HTTP 端点接入天气与时间工具
- 为 LLM 应用提供时区查询与时间转换能力

## 场景标签

 · 领域:LLM 基础设施/MCP 工具服务

## 证据(README 行号)

> L15: A Model Context Protocol (MCP) server that provides weather information using the Open-Meteo API. This server suppo
> L43:  * **stdio** - Standard MCP for desktop clients (Claude Desktop, etc.)
> L101: |**Best For**|Claude Desktop, Cline|Browser-based apps|Modern web apps, APIs|

## 星数曲线

```mermaid
xychart-beta
    title "isdaniel/mcp_weather_server 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-12", "2026-12-22", "2026-12-25"]
    y-axis "stars" 59 --> 62
    line [61, 60, 61, 61]
```

2026-11-26 61 → 2026-12-25 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8813a732967e` · [字段定义](../../DATASET.md)*
