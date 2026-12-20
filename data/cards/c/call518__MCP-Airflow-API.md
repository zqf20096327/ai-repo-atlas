# call518/MCP-Airflow-API

⭐ 54 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/call518/MCP-Airflow-API) · [官网](https://deepwiki.com/call518/MCP-Airflow-API) · 组织维护

**让 MCP 客户端用自然语言操作 Apache Airflow 的服务器**

一个 MCP 服务器，将自然语言请求转换为 Apache Airflow REST API 调用，支持 Airflow 2.x（API v1）与 3.x（API v2），通过 AIRFLOW_API_VERSION 切换。可检查 DAG、任务实例、变量、连接等；默认只读，修改类操作需显式开启 ALLOW_MODIFY_OPERATIONS。提供 MCPB 包、PyPI/uvx、源码与 Docker Compose 四种部署方式，支持 stdio 与 Streamable HTTP 传输，另含可选 MCPO OpenAPI 代理。需要可访问的 Airflow 实例及账号凭据。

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

- 单一服务器同时支持 Airflow 2.x API v1 与 3.x API v2
- 默认只读模式，修改操作需 ALLOW_MODIFY_OPERATIONS=true 开启
- 支持 stdio 与 Streamable HTTP 两种传输方式
- 提供 Claude Desktop MCPB 包与 Docker Compose 一键部署栈

## 适用场景

- 在对话界面用自然语言查询 DAG 运行状态与失败任务
- 让 LLM 客户端触发、暂停、恢复 Airflow 工作流
- 通过 OpenWebUI 为团队搭建 Airflow 运维对话入口

## 场景标签

`工作流自动化` `MLOps` · 领域:效率与自动化

## 证据(README 行号)

> L13: MCP-Airflow-API turns plain-language requests into Apache Airflow REST API
> L21: - Use local stdio or Streamable HTTP transport.

## 星数曲线

```mermaid
xychart-beta
    title "call518/MCP-Airflow-API 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-09", "2026-12-13", "2026-12-20"]
    y-axis "stars" 52 --> 55
    line [54, 53, 54, 54]
```

2026-11-21 54 → 2026-12-20 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `417bde22ad78` · [字段定义](../../DATASET.md)*
