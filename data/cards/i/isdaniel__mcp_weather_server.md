# isdaniel/mcp_weather_server

⭐ 61 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/isdaniel/mcp_weather_server) · 个人维护

**为 MCP 客户端提供天气与空气质量查询的服务器**

基于 Open-Meteo API 的 MCP 服务器，向 Claude Desktop、Cline 等 MCP 客户端提供 8 个工具：当前天气、日期区间天气、结构化天气 JSON、空气质量与污染物详情，以及时区查询与时间转换。无需 API key，支持 stdio、SSE、Streamable HTTP 三种传输模式，可绑定主机/端口并可关闭会话状态。通过 pip、Smithery 安装或 Docker 部署，城市名仅支持英文。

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

- 8 个工具覆盖天气、空气质量与时区操作
- 支持 stdio、SSE、Streamable HTTP 三种传输模式
- 使用免费开放的 Open-Meteo API，无需 API key
- 提供 Docker 镜像部署方式

## 适用场景

- 给 Claude Desktop 等桌面 MCP 客户端接入天气查询
- Web 应用通过 SSE 或 HTTP 端点调用天气数据
- 查询城市空气质量并获取健康建议

## 场景标签

 · 领域:LLM 基础设施/MCP 工具服务

## 证据(README 行号)

> L15: A Model Context Protocol (MCP) server that provides weather information using the Open-Meteo API. This server suppo
> L43:  * **stdio** - Standard MCP for desktop clients (Claude Desktop, etc.)
> L175: This server does not require an API key. It uses the Open-Meteo API, which is free and open-source.

## 星数曲线

```mermaid
xychart-beta
    title "isdaniel/mcp_weather_server 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-22", "2027-01-02"]
    y-axis "stars" 59 --> 62
    line [61, 60, 61, 61]
```

2026-12-04 61 → 2027-01-02 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `72d2c3345ca7` · [字段定义](../../DATASET.md)*
