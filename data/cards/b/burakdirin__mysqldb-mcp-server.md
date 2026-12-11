# burakdirin/mysqldb-mcp-server

⭐ 11 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/burakdirin/mysqldb-mcp-server) · 个人维护

**让 AI 助手通过 MCP 查询 MySQL 数据库的服务器**

基于官方 MySQL Connector/Python、经 stdio 运行的 MCP 服务器，提供 mysql_query 与 mysql_execute 两个工具，默认只读、写操作需 MYSQL_ALLOW_WRITE 显式开启。内建单语句限制、查询超时与并发槽位控制、行数与字节上限截断、内存上限，以及启动与每次调用时的账号只读权限校验；配置仅通过环境变量，支持 TLS 多种模式。提供 Claude Code、通用 MCP 客户端 JSON 配置与 Docker 三种接入方式。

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

- 两个 MCP 工具：只读查询与显式开启的写入执行
- 默认只读并逐次校验账号权限，禁止多语句与 OUTFILE/DUMPFILE
- 超时、并发上限（16）、行数/字节截断等资源控制机制
- 结果以结构化内容与 JSON 文本双通道返回

## 适用场景

- 让 Claude 等 MCP 客户端用自然语言查询 MySQL 数据
- 以专用只读账号安全地开放数据库给 AI 助手
- 在受控前提下让 AI 执行数据变更（opt-in 写入）

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: An MCP server that lets AI assistants explore and query a
> L67: You need uv. The server is started by your MCP client; there is
> L10: ## Tools

## 星数曲线

```mermaid
xychart-beta
    title "burakdirin/mysqldb-mcp-server 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-05 10 → 2026-12-11 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `4a1173763d73` · [字段定义](../../DATASET.md)*
