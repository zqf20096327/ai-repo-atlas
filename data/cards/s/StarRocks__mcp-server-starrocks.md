# StarRocks/mcp-server-starrocks

⭐ 202 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/StarRocks/mcp-server-starrocks) · 组织维护

**让 AI 助手直接执行 SQL 并探索 StarRocks 数据库的 MCP 服务器**

StarRocks 官方 MCP 服务器，在 AI 助手与 StarRocks 数据库之间充当桥梁：提供 SELECT 查询与 DDL/DML 写入工具、库表列举与 schema 读取（starrocks:// 资源）、内部指标访问（proc://）、表/库概览及内存缓存。连接参数支持环境变量、连接 URL、macOS Keychain 与 systemd 加密凭据。运行依赖 Python 3.11+ 与可达的 StarRocks FE 集群，通常由 MCP host 经 uv 自动拉取启动，亦支持 Docker 部署与多种传输模式；SSE 模式已弃用。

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

- 直接 SQL 执行：read_query（SELECT）与 write_query（DDL/DML）
- starrocks:// 资源读取库表 schema，proc:// 访问内部指标
- 表/库概览内存缓存，可按需绕过
- 支持 stdio/SSE/HTTP/Streamable HTTP 四种传输模式与 HTTP 认证

## 适用场景

- 让 AI 助手直接查询和探索 StarRocks 数据库
- 通过对话获取表结构与数据概览
- 在 MCP host 中以标准协议接入 StarRocks 集群

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: # StarRocks Official MCP Server
> L5: The StarRocks MCP Server acts as a bridge between AI assistants and StarRocks databases. It allows for direct SQL ex
> L43: You generally do **not** need to install the package manually — the MCP host launches it for you via `uv` (see Conf

## 星数曲线

```mermaid
xychart-beta
    title "StarRocks/mcp-server-starrocks 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 196 --> 203
    line [197, 198, 199, 200, 201, 202, 202]
```

2026-12-03 197 → 2027-01-01 202（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `81ad6d861893` · [字段定义](../../DATASET.md)*
