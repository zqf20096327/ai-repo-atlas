# w1ccc/sap-data-mcp

⭐ 210 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/w1ccc/sap-data-mcp) · 个人维护 · 中文 README

**让 Claude 等 AI 助手只读查询 SAP S/4HANA 的 MCP 服务**

包含三个 MCP 服务，分别通过 RFC/BAPI（PyRFC + SAP NW RFC SDK）、私有云 OData V2/V4 和公有云 Released API 接入 S/4HANA，合计注册 412 个只读 Tool，覆盖 MM/PP/SD/FI/CO 等 8 个标准模块。安全机制包括只读函数白名单、凭证仅存本机 .env、每次调用写入 JSONL 审计日志；权限由所配置 SAP 账号的角色决定。需 Python 3.12，RFC 路径额外需要 SAP NW RFC SDK；支持 Claude Desktop、Claude Code、Cursor 等 MCP 客户端。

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

- 三个服务合计 412 个只读 Tool，覆盖 8 大标准模块与 Basis 监控
- RFC 调用通过 99 项标准读取函数白名单，无任何写入能力
- 凭证只存本机 .env，日志中显示为 [REDACTED]，每次调用进审计日志
- 支持 Basic 与 OAuth 客户端凭证两种认证方式

## 适用场景

- 用中文直接查询采购订单付款状态等业务问题
- 查询物料库存、供应商未清项、IDoc 与后台作业
- 在不改数据的前提下让 AI 助手接入企业 SAP 系统

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: 让 Claude 等 AI 助手只读查询 SAP S/4HANA 的 MCP 服务，RFC/BAPI、私有云 OData、公有云 API 都能接
> L11: **一句话理解**：如果把 AI 助手看成一位新同事，SAP Data MCP 就是给它开的一个**只读账号，外加一本操作手册**：订单、发票、库存、供应商未清项，它都能自己去 SAP 里查，再用一句话把结论告诉你；但它改不了任何
> L40: > 本地部署和私有云如果走 RFC/BAPI，还需要 SAP NW RFC SDK 和 PyRFC，按 GOLDEN_PATH.md 配置。每个服务都从自己 `server.py` 所在的目录读取 `.env`、`config/`

## 星数曲线

```mermaid
xychart-beta
    title "w1ccc/sap-data-mcp 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6 --> 228
    line [24, 92, 151, 174, 185, 191, 198, 202, 203, 204, 206, 207, 208, 209, 210, 210]
```

2026-11-24 24 → 2026-12-23 210（+186）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e9e658de9496` · [字段定义](../../DATASET.md)*
