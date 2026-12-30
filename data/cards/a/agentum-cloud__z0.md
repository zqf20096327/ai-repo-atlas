# agentum-cloud/z0

⭐ 3 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/agentum-cloud/z0) · [官网](https://agentum.cloud) · 组织维护

**声明式 Go 全栈框架：让 AI 搭建可读的业务应用**

一个以 AI 辅助开发为目标的 Go 开源 Web 框架，基于 PostgreSQL。开发者声明一次数据模型，框架自动提供 OpenAPI 3.1 Web API、HATEOAS 响应、面向 AI agent 的 MCP 服务器（open/run 两个工具）、OIDC 登录（人与 AI）、以数据形式表达的策略引擎和工作流引擎。README 展示 ERP 示例（1,266 行 Go + 138 行 SQL + 131 KB JSON 规则），用 Lean 4 证明核心规则模型，自述未到 1.0、部分功能为 Experimental、无外部安全审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 声明数据模型即获得 API、MCP 服务器、策略与工作流引擎
- MCP 服务器以 open/run 两工具接入 AI agent，遵守与人相同的规则
- 核心规则用 Lean 4 形式化证明（z0-laws），另有自动化测试
- 自述尚无 1.0 与外部安全审计，UI 未完成

## 适用场景

- 与编码 AI 协作搭建订单、退款、审批类业务应用
- 用规则即数据的方式管理权限，AI agent 与人走同一套策略
- 搭建带工作流（等待、撤销、定时）的后台业务系统

## 场景标签

`工作流自动化` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L13:  Declare once. On the left you declare an order: its number, status, total and contact, and what can be done to it,
> L36: |**An MCP server**|AI agents work in your app with two tools, `open` and `run`|
> L102: - **You run a business** and build with AI, or with a developer. You can read and change the rules without touchin

## 星数曲线

```mermaid
xychart-beta
    title "agentum-cloud/z0 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `299292fc980a` · [字段定义](../../DATASET.md)*
