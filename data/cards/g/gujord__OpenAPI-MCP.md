# gujord/OpenAPI-MCP

⭐ 69 · Python · MIT · 推送 2026-11-05 · [GitHub](https://github.com/gujord/OpenAPI-MCP) · [官网](https://github.com/gujord/OpenAPI-MCP) · 个人维护

**把 OpenAPI 规格转成 MCP 工具的代理，供 AI agent 调用外部 API**

运行在 MCP 客户端与上游 API 之间的代理服务器：读取 OpenAPI 文档（本地 JSON/YAML 或 HTTP URL），把允许的操作暴露为 MCP 工具，并生成 schema 资源、用法提示与 dry_run 请求预览。基于 FastMCP 实现 stdio/HTTP/SSE 传输；默认不暴露任何操作，需通过白名单显式放行；支持静态头、OAuth 客户端凭据、用户名密码三种上游认证。限制：不支持 form/multipart/XML 请求体与外部 schema 引用，暂无按用户授权层。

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

- 把 OpenAPI 操作动态映射为 MCP 工具，无需为每个 API 写封装
- 默认零暴露，需 MCP_ALLOWED_OPERATIONS 白名单显式放行
- dry_run 参数返回未执行的请求预览
- 支持 stdio/HTTP/SSE 传输与静态头、OAuth、账号密码三种上游认证

## 适用场景

- 让支持 MCP 的客户端（如 Claude Desktop）调用已有 REST API
- 按白名单安全地暴露内部 API 的部分只读操作
- 接入带 API Key 或 OAuth 凭据的上游服务

## 场景标签

 · 领域:LLM 基础设施/MCP 工具集成

## 证据(README 行号)

> L7: OpenAPI-MCP exposes operations from an OpenAPI document as MCP tools. It also
> L9: FastMCP for MCP transport and tool registration.

## 星数曲线

```mermaid
xychart-beta
    title "gujord/OpenAPI-MCP 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-09", "2026-12-13", "2026-12-22", "2026-12-25"]
    y-axis "stars" 68 --> 72
    line [69, 70, 71, 70, 69, 69]
```

2026-11-26 69 → 2026-12-25 69（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `50b5425ccf57` · [字段定义](../../DATASET.md)*
