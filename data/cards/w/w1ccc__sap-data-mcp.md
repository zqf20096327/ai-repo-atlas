# w1ccc/sap-data-mcp

⭐ 204 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/w1ccc/sap-data-mcp) · 个人维护 · 中文 README

**让 AI 助手只读查询 SAP S/4HANA 的 MCP 服务**

提供三个只读 MCP 服务，分别通过 RFC/BAPI（PyRFC + SAP NW RFC SDK）、私有云 OData V2/V4 与公有云 Released API 接入 S/4HANA，合计注册 412 个只读 Tool，覆盖 MM/IM、PP、SD、FI、CO 等 8 个标准模块。RFC 调用走 99 项标准读取函数白名单，HTTP 只发固定 GET；凭证仅存本机 .env 并在日志中脱敏，每次调用写入 jsonl 审计日志，结果带 ok/not_found/partial/error 状态。需 Python 3.12 与支持 MCP 的客户端，RFC 部分另需 SAP NW RFC SDK。非 SAP 官方产品。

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

- 三个服务合计 412 个只读 Tool，覆盖 8 大标准模块
- RFC 白名单 99 项标准读取函数，HTTP 仅发固定 GET，无写入能力
- 凭证只在本机 .env，日志脱敏，每次调用写入审计日志
- 支持 Claude Desktop、Claude Code、Cursor 等支持 MCP 的客户端

## 适用场景

- 用中文向 AI 助手查询采购订单、发票、供应商未清项等业务数据
- 替代在 SAP GUI 里逐个事务码手工查数
- 排查短转储、后台作业、IDoc 等系统监控问题

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: 让 Claude 等 AI 助手只读查询 SAP S/4HANA 的 MCP 服务，RFC/BAPI、私有云 OData、公有云 API 都能接
> L11: **一句话理解**：如果把 AI 助手看成一位新同事，SAP Data MCP 就是给它开的一个**只读账号，外加一本操作手册**：订单、发票、库存、供应商未清项，它都能自己去 SAP 里查，再用一句话把结论告诉你；但它改不了任何
> L63: 为了说清楚边界：SAP Data MCP **只读**，不创建、不修改、不过账、不审批任何单据；它调用 SAP 标准接口，**不会**去操作 SAP GUI 或 Fiori 页面；它返回 SAP 给出的数据，**不替你下结论**，

## 星数曲线

```mermaid
xychart-beta
    title "w1ccc/sap-data-mcp 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 6 --> 222
    line [24, 92, 151, 174, 185, 191, 198, 202, 203, 204, 204]
```

2026-11-23 24 → 2026-12-07 204（+180）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `820160a3d572` · [字段定义](../../DATASET.md)*
