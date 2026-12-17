# w1ccc/sap-data-mcp

⭐ 208 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/w1ccc/sap-data-mcp) · 个人维护 · 中文 README

**让 Claude 等 AI 助手只读查询 SAP S/4HANA 的 MCP 服务**

提供三个只读 MCP 服务器，分别通过 RFC/BAPI（PyRFC + SAP NW RFC SDK）、私有云 OData V2/V4 和公有云 Released API 接入 S/4HANA，共注册 412 个只读 Tool，覆盖 MM/IM、PP、SD、FI、CO 等 8 大模块。安全机制：RFC 白名单限 99 个标准读取函数、HTTP 只发 GET、凭证存本机 .env 并在日志中脱敏、每次调用写 JSONL 审计日志。无写入能力，不操作 SAP GUI/Fiori。需 Python 3.12 与支持 MCP 的客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个服务共 412 个只读 Tool，覆盖 8 大 SAP 标准模块
- RFC 走 99 项标准读取函数白名单，无任何写入能力
- 凭证只存本机 .env，日志中显示为 [REDACTED]
- 每次调用写审计日志，可用 get_tool_call_log 回看

## 适用场景

- 用中文向 AI 助手查询订单、发票、库存等 SAP 业务数据
- 让 AI 排查付款冻结、IDoc 错误、后台作业等运维问题
- 在不给 AI 写权限的前提下安全接入 ERP 只读查询

## 场景标签

 · 领域:企业软件/ERP 数据接入

## 证据(README 行号)

> L7: 让 Claude 等 AI 助手只读查询 SAP S/4HANA 的 MCP 服务，RFC/BAPI、私有云 OData、公有云 API 都能接
> L11: **一句话理解**：如果把 AI 助手看成一位新同事，SAP Data MCP 就是给它开的一个**只读账号，外加一本操作手册**：订单、发票、库存、供应商未清项，它都能自己去 SAP 里查，再用一句话把结论告诉你；但它改不了任何
> L59: - **用你已经在用的 AI 工具**：Claude Desktop、Claude Code、Cursor 等支持 MCP 的客户端都能直接连，不需要另外搭平台或写 Agent。

## 星数曲线

```mermaid
xychart-beta
    title "w1ccc/sap-data-mcp 星数(近 13 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 6 --> 225
    line [24, 92, 151, 174, 185, 191, 198, 202, 203, 204, 206, 207, 207]
```

2026-11-23 24 → 2026-12-17 207（+183）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4fec690354fd` · [字段定义](../../DATASET.md)*
