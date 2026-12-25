# openapi/mcp-server

⭐ 22 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/openapi/mcp-server) · [官网](https://console.openapi.com) · 组织维护

**Openapi® 官方 MCP SDK 与可运行服务器，让 AI agent 接入 openapi.com API**

openapi.com 的官方 Python MCP SDK，以 PyPI 包发布，可用作开箱即用的 MCP 网关服务器，也可作为 Python 库嵌入自有项目包装 openapi.com API。配置全部通过环境变量完成，支持本地/GCS/S3 存储后端与 Redis/Memcached 缓存用于异步回调结果共享；Bearer Token 由客户端透传，服务器不直接处理敏感凭据；提供 Docker Compose 部署与 VS Code 一键远程调试配置。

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

- 单命令启动 MCP 服务器（uvx/pipx），无需克隆仓库
- Bearer Token 客户端透传的代理模式，凭据不经服务器处理
- 本地/GCS/S3 三种存储后端与 Redis/Memcached 缓存
- VS Code 一键 Docker 远程调试与源码热加载

## 适用场景

- 让 Claude Desktop、VS Code Copilot 等 MCP 客户端调用 openapi.com 的认证 API
- 在自己的 Python 项目中构建包装 openapi.com API 的定制 MCP 服务器
- 处理返回 ZIP/PDF 等大文件的 API 并提供下载端点

## 场景标签

 · 领域:LLM 基础设施/MCP

## 证据(README 行号)

> L17:  The official Python MCP SDK and ready-to-run MCP server for Openapi®
> L30: Welcome to **`openapi-mcp-sdk`**, this is the official openapi.com MCP SDK.
> L34: - **Ready-to-use server** — run the MCP gateway directly from the package with a

## 星数曲线

```mermaid
xychart-beta
    title "openapi/mcp-server 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-26 22 → 2026-12-25 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d37f123f6b60` · [字段定义](../../DATASET.md)*
