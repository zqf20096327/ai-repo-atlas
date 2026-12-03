# peakflames/PolarionMcpServers

⭐ 43 · C# · MIT · 推送 2026-10-30 · [GitHub](https://github.com/peakflames/PolarionMcpServers) · 个人维护

**让 AI 客户端通过 MCP 读取 Polarion ALM 数据的服务器**

为 Polarion 应用生命周期管理（ALM）提供 MCP 服务器实现，向 MCP 客户端暴露约 18 个只读工具：文档元数据/大纲/修订历史读取、WorkItem 内容/详情/历史获取、跨文档与项目级检索、自定义字段列举，另有需显式开启的只读 SQL 查询工具。提供两个项目：面向服务器部署的 Streamable HTTP 版（无状态，支持可选 OAuth 2.1 与按调用者 RBAC）与面向本地工作站的 stdio 控制台版。附 REST API（API key 鉴权）、健康检查与 Scalar API 文档。Docker 镜像部署为主，也可从 releases 下载可执行文件本地运行；README 提示不要以多副本方式运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18+ 个 MCP 工具覆盖 Polarion 文档与 WorkItem 的只读访问
- Streamable HTTP 服务器支持可选 OAuth 2.1 与按调用者 RBAC
- 可选只读 SQL 查询工具（SqlQueryTool:Enabled 开启）
- REST API 与官方 Polarion REST API 规范对齐

## 适用场景

- 让 Claude Desktop、VS Code、Cline 等 MCP 客户端查询 Polarion 工作项与文档
- 对多个 Polarion 实例做统一的服务器端集成与权限控制
- 需要追溯 WorkItem 修订历史与链接关系的研发管理场景

## 场景标签

`文档解析` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: This repository contains Model Context Protocol (MCP) server implementations for Polarion Application Lifecycle Mana
> L25: - **PolarionRemoteMcpServer**: Streamable HTTP MCP server for server-based installations. Stateless, with optional 

## 星数曲线

```mermaid
xychart-beta
    title "peakflames/PolarionMcpServers 星数(近 4 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-12-03"]
    y-axis "stars" 40 --> 44
    line [42, 41, 43, 43]
```

2026-10-31 42 → 2026-12-03 43（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `47fa609d4b6f` · [字段定义](../../DATASET.md)*
