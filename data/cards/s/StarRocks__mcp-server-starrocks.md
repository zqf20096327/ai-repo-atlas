# StarRocks/mcp-server-starrocks

⭐ 197 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/StarRocks/mcp-server-starrocks) · 组织维护

**连接 AI 助手与 StarRocks 数据库的 MCP 服务器**

StarRocks 官方 MCP 服务器，在 AI 助手与 StarRocks 集群（FE 服务，MySQL 协议，默认 localhost:9030）之间充当桥梁。提供 SELECT 与 DDL/DML 的 SQL 执行、库表与 schema 探索（starrocks:// 资源）、内部指标访问（proc://）、表/库概览摘要与内存缓存，以及查询结果生成 Plotly 图表。通过环境变量或连接 URL 配置，支持 stdio/SSE/HTTP/Streamable HTTP 四种传输模式，支持 Arrow Flight SQL（ADBC）协议、macOS Keychain 与 systemd 加密凭据存取密码。需 Python 3.11+ 与 uv，可用 Docker 构建运行。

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

- read_query/write_query 直接执行 SQL，含库表与 schema 探索资源
- query_and_plotly_chart 从查询结果生成 Plotly 图表
- 表/库概览内存缓存，可配置输出字符上限（默认 20000）
- 支持 Arrow Flight SQL、macOS Keychain 与 systemd 加密凭据

## 适用场景

- 让 Claude 等 MCP 客户端直接查询和探索 StarRocks 数据库
- 通过对话生成 SQL 并将结果绘制成图表
- 以只读方式获取表结构与数据概览供 AI 分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: # StarRocks Official MCP Server
> L5: The StarRocks MCP Server acts as a bridge between AI assistants and StarRocks databases. It allows for direct SQL ex
> L24: - A reachable **StarRocks** cluster (FE service). By default the server connects to `localhost:9030` over the MySQL

## 星数曲线

```mermaid
xychart-beta
    title "StarRocks/mcp-server-starrocks 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-22", "2026-12-05"]
    y-axis "stars" 194 --> 198
    line [196, 195, 196, 197, 197]
```

2026-11-02 196 → 2026-12-05 197（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `1b6855cbdfb9` · [字段定义](../../DATASET.md)*
