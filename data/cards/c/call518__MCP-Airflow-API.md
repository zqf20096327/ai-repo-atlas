# call518/MCP-Airflow-API

⭐ 54 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/call518/MCP-Airflow-API) · [官网](https://deepwiki.com/call518/MCP-Airflow-API) · 组织维护

**MCP 服务器：用自然语言查询和操作 Apache Airflow 工作流**

将自然语言请求转换为 Apache Airflow REST API 调用的 MCP 服务器，支持 Airflow 2.x（API v1）与 3.x（API v2），由 AIRFLOW_API_VERSION 切换。提供检查 DAG、DAG run、任务实例、池、变量、连接与集群健康等工具，并可在配置账户权限内触发、暂停和管理 Airflow 资源。支持 stdio 与 Streamable HTTP 传输，可接入 Claude Desktop（MCPB 包）、OpenWebUI 及任意 MCP 客户端，另提供可选 MCPO OpenAPI 代理。经 PyPI、Docker Compose 与源码方式分发，MIT 许可。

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

- 一个服务器同时支持 Airflow 2.x API v1 与 3.x API v2
- 提供 43/45+ 个工具覆盖 DAG、任务实例、XCom、池、变量、监控等
- 支持 stdio 与 Streamable HTTP 传输及 Bearer 认证
- 提供 Claude Desktop MCPB 安装包与 Docker Compose 栈

## 适用场景

- 用对话查看正在运行的 DAG 和失败任务实例
- 以自然语言触发指定日期参数的 ETL DAG
- 通过 MCP 客户端监控 Airflow 集群健康状态

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: MCP-Airflow-API turns plain-language requests into Apache Airflow REST API
> L22: - Run with Claude Desktop, OpenWebUI, any MCP client, or the optional MCPO

## 星数曲线

```mermaid
xychart-beta
    title "call518/MCP-Airflow-API 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 51 --> 55
    line [52, 53, 54, 52, 54, 54]
```

2026-10-29 52 → 2026-12-01 54（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `368df76e1f60` · [字段定义](../../DATASET.md)*
