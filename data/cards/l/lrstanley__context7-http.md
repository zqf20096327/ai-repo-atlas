# lrstanley/context7-http

⭐ 23 · Go · MIT · 推送 2026-11-23 · [GitHub](https://github.com/lrstanley/context7-http) · 个人维护

**支持 HTTP 流式传输的 Context7 MCP 服务器，无需本地安装**

Context7 项目的 MCP 服务器实现，支持 HTTP streamable 传输，使 MCP 客户端可远程访问而无需本地安装组件。提供 resolve-library-uri 与 search-library-docs 两个工具用于查找库并检索其文档。以 Go 编写并发布二进制与 ghcr 容器镜像，可自托管部署，支持 --bind-addr、--trusted-proxies 等服务器配置。使用 Context7 API v1，README 警告 v1 可能被移除且 v2 需 API key 并有更严格限流。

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

- 支持 HTTP streamable 传输的 MCP 协议端点（协议版本 2025-03-26 至 2026-07-28）
- 提供 resolve-library-uri 与 search-library-docs 工具
- 提供 ghcr 容器镜像，可自托管远程访问
- 支持反向代理场景的 trusted-proxies 配置

## 适用场景

- 为 Cursor、VS Code 等 MCP 客户端远程提供 Context7 文档检索
- 自托管 Context7 服务，团队共享 MCP 端点
- 无需本地安装即可在任何环境接入 MCP 服务器

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L47: **context7-http** is a MCP server that supports HTTP streaming for the Context7 project.
> L51: - Provides `resolve-library-uri` and `search-library-docs` tools for finding libraries, and searching their documen

## 星数曲线

```mermaid
xychart-beta
    title "lrstanley/context7-http 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-25 23 → 2026-12-24 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a6290e1185a7` · [字段定义](../../DATASET.md)*
