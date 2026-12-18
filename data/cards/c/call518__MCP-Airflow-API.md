# call518/MCP-Airflow-API

⭐ 54 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/call518/MCP-Airflow-API) · [官网](https://deepwiki.com/call518/MCP-Airflow-API) · 组织维护

**让 MCP 客户端用自然语言操作 Apache Airflow 的服务器**

MCP 服务器，将自然语言请求转换为 Apache Airflow REST API 调用，覆盖 DAG、DAG 运行、任务实例、池、变量、连接与集群健康等查询与操作，共 43-45+ 个工具。面向 Airflow 运维与数据工程用户，经 Claude Desktop、OpenWebUI 或任意 MCP 客户端接入。默认只读，改状态操作需 ALLOW_MODIFY_OPERATIONS=true 开启；支持 stdio 与 Streamable HTTP 传输、Bearer 认证；通过 AIRFLOW_API_VERSION 兼容 Airflow 2.x（API v1）与 3.x（API v2）。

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

- 单一服务器通过 AIRFLOW_API_VERSION 同时支持 Airflow 2.x（43 工具）与 3.x（45+ 工具）
- 默认只读模式，修改操作需显式开启 ALLOW_MODIFY_OPERATIONS
- 支持 stdio 与 Streamable HTTP 传输及 Bearer 认证
- 提供 Claude Desktop MCPB 安装包与 OpenWebUI Docker Compose 方案

## 适用场景

- 在聊天中用自然语言查看正在运行的 DAG 和失败任务实例
- 触发、暂停、恢复 DAG 而无需手动调 REST API
- 远程检查 Airflow 集群健康状况与配置

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: MCP-Airflow-API turns plain-language requests into Apache Airflow REST API
> L22: - Run with Claude Desktop, OpenWebUI, any MCP client, or the optional MCPO
> L172: - Claude Desktop MCPB, generic stdio/Streamable HTTP MCP clients, OpenWebUI,

## 星数曲线

```mermaid
xychart-beta
    title "call518/MCP-Airflow-API 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-12-09", "2026-12-13", "2026-12-18"]
    y-axis "stars" 52 --> 55
    line [54, 53, 54, 54]
```

2026-11-19 54 → 2026-12-18 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `eeab6b41fb43` · [字段定义](../../DATASET.md)*
