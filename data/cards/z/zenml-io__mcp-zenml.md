# zenml-io/mcp-zenml

⭐ 49 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/zenml-io/mcp-zenml) · [官网](https://www.zenml.io) · 组织维护

**将 MCP 客户端接入 ZenML MLOps/LLMOps 管线的服务器**

实现 Model Context Protocol 的服务器，让 Claude Desktop、Cursor、VS Code 等 MCP 客户端通过 ZenML API 读取和操作 ZenML 资源：覆盖 stacks、pipelines、runs、deployments、models、artifacts 等实体的查询，并支持经 snapshot 触发新管线运行。提供 compact/legacy 两种工具档案与 read_only/read_write 写策略，2.0 起默认 17 个通用工具。要求 MCP Python SDK 2.2.0 与 ZenML 0.96.4+；不覆盖 ZenML Cloud 管理与密钥 CRUD 等管理操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 17 个通用 MCP 工具（compact 档案）读取与变更 ZenML 资源
- 支持 ZENML_MCP_WRITE_POLICY=read_only 写策略与 legacy 兼容档案
- 可经 snapshot/run 模板触发 ZenML 管线运行，返回日志与部署信息
- 提供两个实验性 MCP Apps：管线运行仪表盘与活动图表

## 适用场景

- 在 Cursor/Claude Desktop 里查询管线运行状态与步骤日志
- 通过对话式客户端触发 ZenML 管线运行
- 排查 MCP/ZenML 环境配置问题

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L4: This project implements a [Model Context Protocol
> L5: (MCP)](https://modelcontextprotocol.io/introduction) server for interacting with
> L26: ZenML is an open-source platform for building and managing ML and AI pipelines.

## 星数曲线

```mermaid
xychart-beta
    title "zenml-io/mcp-zenml 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-12-06", "2026-12-09", "2026-12-12"]
    y-axis "stars" 47 --> 50
    line [49, 48, 49, 49]
```

2026-11-13 49 → 2026-12-12 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `02873e72cd00` · [字段定义](../../DATASET.md)*
