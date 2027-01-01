# siemens/polarion-mcp-server

⭐ 8 · MIT · 推送 2026-12-15 · [GitHub](https://github.com/siemens/polarion-mcp-server) · [官网](https://docs.sw.siemens.com/en-US/doc/230235217/PL20260609990343258.polarion_help_sc.vhb0395745403420/ect6483442721433) · 组织维护

**Siemens Polarion ALM 官方 MCP 服务器：让 AI 助手安全访问 ALM 数据**

Polarion 2612 起内置的官方 MCP 服务器，运行在 Polarion 服务器内部，通过 Streamable HTTP 与个人访问令牌鉴权，让 MCP 兼容的 AI 助手与 Agent 以用户自身身份访问需求、测试、LiveDocs、计划与追溯数据。提供约 30 个工具，覆盖 Work Item 增查改、链接与追溯、文档、评论、测试运行、计划等；所有调用走 Polarion REST API，权限与工作流照常生效。本仓库仅含文档与配置示例，服务器本体随 Polarion 发行，支持需走 Siemens Support。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 30 个工具，覆盖 Work Item、追溯链接、LiveDocs、测试与计划
- 以连接用户身份经 Polarion REST API 调用，权限/工作流/审计照常生效
- Streamable HTTP 传输 + 个人访问令牌鉴权，默认关闭由管理员开启

## 适用场景

- 用自然语言查询项目覆盖率、待办项与变更归属
- 在对话中创建需求、测试用例并建立追溯链接
- 做需求变更影响分析与审计准备

## 场景标签

 · 领域:软件工程/应用生命周期管理（ALM）集成

## 证据(README 行号)

> L3:  The official Model Context Protocol (MCP) server for Siemens Polarion ALM. It is built into Polarion and gives your
> L18: The **official Polarion MCP server** ships with Polarion 2612 and later. It runs inside your Polarion server, so th

## 星数曲线

```mermaid
xychart-beta
    title "siemens/polarion-mcp-server 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-21", "2026-12-28", "2027-01-01"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-19 6 → 2027-01-01 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `010fed2593ec` · [字段定义](../../DATASET.md)*
