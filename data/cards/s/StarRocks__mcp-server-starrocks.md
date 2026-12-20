# StarRocks/mcp-server-starrocks

⭐ 200 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/StarRocks/mcp-server-starrocks) · 组织维护

**连接 AI 助手与 StarRocks 数据库的 MCP 服务器**

StarRocks 官方 MCP 服务器，在 AI 助手与 StarRocks 集群之间提供桥接：支持只读 SELECT 与 DDL/DML 查询执行、数据库/表探索、表与库级概览（含列定义、行数、样本数据）、基于 Plotly 的查询结果可视化，以及内部系统指标读取；概览结果带内存缓存，支持通过环境变量或连接 URL 配置。提供 stdio/SSE/HTTP/Streamable HTTP 四种传输模式，可用 uv 运行已发布包或以 Docker 部署，HTTP 模式可接入多种 FastMCP 认证提供方。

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

- 提供 read_query/write_query 等 SQL 执行与 starrocks://、proc:// 资源访问
- query_and_plotly_chart 工具从查询结果直接生成 Plotly 图表
- 表/库概览内存缓存，可按需绕过
- 支持文件、macOS Keychain、systemd 加密凭据等多种密码注入方式

## 适用场景

- 让 AI 助手直接查询和探索 StarRocks 数据库
- 通过对话生成查询结果的可视化图表
- 以 MCP 协议为团队数据平台提供统一 AI 接入端点

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: # StarRocks Official MCP Server
> L5: The StarRocks MCP Server acts as a bridge between AI assistants and StarRocks databases. It allows for direct SQL ex
> L57: The MCP server is typically run via an MCP host. Configuration is passed to the host, specifying how to launch the 

## 星数曲线

```mermaid
xychart-beta
    title "StarRocks/mcp-server-starrocks 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 195 --> 201
    line [196, 197, 198, 199, 200, 200]
```

2026-11-21 196 → 2026-12-20 200（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `e0e46eaaae54` · [字段定义](../../DATASET.md)*
