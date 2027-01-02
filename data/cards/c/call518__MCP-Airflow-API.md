# call518/MCP-Airflow-API

⭐ 54 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/call518/MCP-Airflow-API) · [官网](https://deepwiki.com/call518/MCP-Airflow-API) · 组织维护

**MCP 服务器：用自然语言操作 Apache Airflow 工作流**

将自然语言请求转换为 Apache Airflow REST API 调用的 MCP 服务器。同一服务器通过 AIRFLOW_API_VERSION 支持 Airflow 2.x（API v1，43 工具）与 3.x（API v2，45+ 工具），可检查 DAG、任务实例、池、变量、连接与集群健康；默认只读，需 ALLOW_MODIFY_OPERATIONS=true 才能触发、暂停等变更操作。支持 stdio 与 Streamable HTTP 传输，可接入 Claude Desktop、Claude Code、OpenWebUI 等 MCP 客户端，另有可选 MCPO OpenAPI 代理。提供 PyPI、Docker Compose、MCPB 等安装途径，要求 Python 3.12+。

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

- 同一服务器兼容 Airflow 2.x API v1 与 3.x API v2
- 默认只读模式，修改操作需显式开启 ALLOW_MODIFY_OPERATIONS
- 支持 stdio 与 Streamable HTTP 两种传输方式
- 提供 MCPB 扩展包与 Docker Compose 一键部署

## 适用场景

- 通过对话查询 DAG 运行状态与失败任务实例
- 自然语言触发或暂停 Airflow 工作流
- 在 OpenWebUI 中接入 Airflow 集群进行运维问答

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: MCP-Airflow-API turns plain-language requests into Apache Airflow REST API
> L22: - Run with Claude Desktop, OpenWebUI, any MCP client, or the optional MCPO
> L41: An MCP client connects to a model provider and reaches Airflow through the MCP server, optionally via MCPO

## 星数曲线

```mermaid
xychart-beta
    title "call518/MCP-Airflow-API 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-13", "2027-01-02"]
    y-axis "stars" 52 --> 55
    line [54, 53, 54, 54]
```

2026-12-04 54 → 2027-01-02 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b759cf87229d` · [字段定义](../../DATASET.md)*
