# yandex-cloud/mcp

⭐ 52 · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/yandex-cloud/mcp) · 组织维护

**Yandex Cloud 官方 MCP 服务器集：让 AI 应用接入并管理云资源**

Yandex Cloud 提供的一组专用 MCP 服务器，通过 Model Context Protocol 将 AI 应用连接到 Yandex Cloud，覆盖可观测性、部署、IAM、搜索与知识、Serverless、数据平台等类别的十余个服务器。客户端支持 stdio（NPM 分发，Node.js 18+）与 Streamable HTTP 两种接入方式，支持 OAuth 浏览器登录或 CLI profile/IAM token 认证，默认提供 clouds_list、folders_list、service_accounts_list、documentation_generative_search 等工具，可经 --servers 参数聚合多个服务器工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 Observability、Deployment、IAM、Serverless、数据平台等类别的 MCP 服务器
- NPM 客户端（stdio）与 Streamable HTTP 两种接入方式
- OAuth 浏览器登录，无需预装 yc CLI；亦支持 CLI profile 与 IAM token
- 默认工具含云/文件夹/服务账号管理与文档生成式搜索，可聚合多服务器工具

## 适用场景

- 用 AI 助手管理 Yandex Cloud 基础设施与 IAM 权限
- 部署简单应用到 Compute/S3/YDB 等 Yandex Cloud 服务
- 在对话中实时检索 Yandex Cloud 官方文档或网页搜索

## 场景标签

 · 领域:云服务/AI 基础设施

## 证据(README 行号)

> L3: Specialized MCP servers for interacting with Yandex Cloud using the MCP protocol.
> L89: #### 1. NPM Client (Stdio)
> L33: Using provided MCP servers, you can manage Yandex Cloud infrastructure either for "VibeDevOps" and complex AI-autom

## 星数曲线

```mermaid
xychart-beta
    title "yandex-cloud/mcp 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 50 --> 55
    line [51, 53, 54, 52, 52]
```

2026-11-21 51 → 2026-12-20 52（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9fa14db7c4e4` · [字段定义](../../DATASET.md)*
