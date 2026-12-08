# SAP/aas-mcp-server

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/SAP/aas-mcp-server) · 组织维护

**把 AAS 数字孪生 API 暴露为 MCP 工具的桥接服务器**

OpenAPI-to-MCP 桥接适配器：读取 IDTA Part 2 的 AAS OpenAPI 规范，按 config.yaml 选择组件并可用实现过滤与通配符裁剪暴露的端点，将其注册为 Model Context Protocol 工具，供 MCP 客户端调用任意 AAS 兼容后端（SAP BNAC、Eclipse BaSyx、FA³ST 等）。支持 stdio 与 HTTP 传输、OAuth 2.1+PKCE 鉴权、静态/转发请求头、速率限制、JSON 行审计日志与 OpenTelemetry 追踪。提供 GitHub Container Registry 多架构镜像，需 Python 3.12+ 或 Docker 运行。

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

- 从 AAS OpenAPI 规范自动生成 MCP 工具，支持端点交集过滤与通配符裁剪
- 支持 stdio 与 HTTP 传输，HTTP 模式带 OAuth 2.1 + PKCE 鉴权与速率限制
- 每次工具调用可输出 JSON 行审计日志并接入 OpenTelemetry 追踪
- 发布 ghcr.io 多架构镜像（amd64/arm64），附 SBOM 与构建来源证明

## 适用场景

- 让 MCP 客户端（如 Claude Desktop/Claude Code）查询和操作工业 4.0 资产管理壳后端
- 在数字孪生平台与 LLM agent 之间建立受控的工具接入层
- 远程部署需要 OAuth 鉴权、审计日志与调用追踪的企业场景

## 场景标签

 · 领域:工业软件/数字孪生基础设施

## 证据(README 行号)

> L6: > OpenAPI-to-MCP bridge for Asset Administration Shell (AAS) APIs
> L8: An AAS MCP adapter that exposes configured Asset Administration Shell APIs as Model Context Protocol tools, enabling
> L100: The same `aas-mcp-server` binary works with all MCP-compatible clients — the server

## 星数曲线

```mermaid
xychart-beta
    title "SAP/aas-mcp-server 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-08"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-06 10 → 2026-12-08 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c1308bf917a7` · [字段定义](../../DATASET.md)*
