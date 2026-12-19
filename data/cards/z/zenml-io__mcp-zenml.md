# zenml-io/mcp-zenml

⭐ 49 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/zenml-io/mcp-zenml) · [官网](https://www.zenml.io) · 组织维护

**将 MCP 客户端连接到 ZenML MLOps/LLMOps 流水线 API 的服务器**

实现 Model Context Protocol 的服务器，让 Cursor、Claude Desktop 等 MCP 客户端读取并操作 ZenML 平台的 API 数据，覆盖用户、Stack、流水线、运行记录、工件、模型版本等实体，并提供 trigger_pipeline 触发流水线执行、日志读取与仪表盘打开等工具。默认 compact 档提供 17 个工具，可切换 legacy 档兼容旧工具名；写策略支持 read_only。README 声明本仓库已计划弃用，功能迁入 zenml 主仓库的 zenml mcp 命令。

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

- 以 MCP 工具形式暴露 ZenML 实体读取与流水线触发
- compact/legacy 两种工具档位与 read_only 写策略
- get_step_logs 支持分页、截断标记与 tail 取最新
- report_feedback 生成预填 GitHub issue 链接

## 适用场景

- 在 IDE 或 Claude Desktop 中用自然语言查询流水线运行状态
- 通过对话触发基于 snapshot 的流水线执行
- 读取步骤日志与部署日志做问题诊断

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L13: This project implements a [Model Context Protocol
> L14: (MCP)](https://modelcontextprotocol.io/introduction) server for interacting with
> L42: The server provides MCP tools to access core read functionality from the ZenML

## 星数曲线

```mermaid
xychart-beta
    title "zenml-io/mcp-zenml 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-06", "2026-12-09", "2026-12-19"]
    y-axis "stars" 47 --> 50
    line [49, 48, 49, 49]
```

2026-11-20 49 → 2026-12-19 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `5a90f7e2ddb7` · [字段定义](../../DATASET.md)*
