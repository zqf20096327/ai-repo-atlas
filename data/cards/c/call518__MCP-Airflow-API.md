# call518/MCP-Airflow-API

⭐ 54 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/call518/MCP-Airflow-API) · [官网](https://deepwiki.com/call518/MCP-Airflow-API) · 个人维护

**给 Airflow 用户的 MCP 服务器：用自然语言查询和操作工作流**

将自然语言请求转换为 Apache Airflow REST API 调用的 MCP 服务器，支持 Airflow 2.x（API v1）与 3.x（API v2），通过 AIRFLOW_API_VERSION 切换。提供 DAG、任务实例、池、变量、连接、集群健康等约 43-45 个工具；默认只读，需设置 ALLOW_MODIFY_OPERATIONS=true 才开放触发/暂停等变更操作。支持 stdio 与 Streamable HTTP 传输，可配 Claude Desktop（MCPB 包）、OpenWebUI（Docker Compose）或经 MCPO 兼容 OpenAPI 客户端。要求 Python 3.12+ 与可访问的 Airflow API 账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同时支持 Airflow 2.x API v1 与 3.x API v2
- 默认只读模式，变更操作需显式开启 ALLOW_MODIFY_OPERATIONS
- 提供 Claude Desktop MCPB 安装包与 OpenWebUI Docker Compose 部署
- 可选 MCPO 代理兼容 OpenAPI 客户端

## 适用场景

- 用自然语言查看正在运行的 DAG 和最近失败的任务实例
- 在 OpenWebUI 聊天界面中管理 Airflow 集群
- 以只读方式让 LLM 客户端安全巡检调度集群状态

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: MCP-Airflow-API turns plain-language requests into Apache Airflow REST API
> L21: - Use local stdio or Streamable HTTP transport.
> L22: - Run with Claude Desktop, OpenWebUI, any MCP client, or the optional MCPO

## 星数曲线

```mermaid
xychart-beta
    title "call518/MCP-Airflow-API 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-13", "2026-12-26"]
    y-axis "stars" 52 --> 55
    line [54, 53, 54, 54]
```

2026-11-27 54 → 2026-12-26 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7d9a5b540316` · [字段定义](../../DATASET.md)*
