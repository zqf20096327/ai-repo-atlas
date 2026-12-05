# w1ccc/sap-data-mcp

⭐ 203 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/w1ccc/sap-data-mcp) · 个人维护 · 中文 README

**让 Claude 等 AI 助手只读查询 SAP S/4HANA 的 MCP 服务**

提供三个只读 MCP 服务：RFC/BAPI（PyRFC + SAP NW RFC SDK）、私有云 OData V2/V4、公有云 Released API，合计注册 412 个只读 Tool，覆盖 MM/IM、PP、SD、FI、CO 等 8 大模块。RFC 调用经 98 项标准读取函数白名单，HTTP 只发固定 GET；凭证仅存本机 .env 并在日志中脱敏，每次调用写入 JSONL 审计日志。结果保留 SAP 原始字段并带 ok/not_found/partial/error 状态。仅支持只读，不创建、修改或过账单据。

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
- 只读白名单机制：RFC 经 98 项标准读取函数白名单，HTTP 只发固定 GET
- 凭证只存本机 .env，日志中显示为 [REDACTED]，TLS 校验开启
- 每次调用写入审计日志，可用 get_tool_call_log 回看

## 适用场景

- 用中文向 AI 助手查询采购订单、发票与供应商未清项
- 让 AI 助手检查系统短转储、后台作业与入站 IDoc
- 在不开放写入的前提下让 AI 读取企业 SAP 业务数据

## 场景标签

 · 领域:企业数据集成/ERP

## 证据(README 行号)

> L7: 让 Claude 等 AI 助手只读查询 SAP S/4HANA 的 MCP 服务，RFC/BAPI、私有云 OData、公有云 API 都能接
> L63: 为了说清楚边界：SAP Data MCP **只读**，不创建、不修改、不过账、不审批任何单据；它调用 SAP 标准接口，**不会**去操作 SAP GUI 或 Fiori 页面；它返回 SAP 给出的数据，**不替你下结论**，

## 星数曲线

```mermaid
xychart-beta
    title "w1ccc/sap-data-mcp 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 7 --> 220
    line [24, 92, 151, 174, 185, 191, 198, 202, 203, 203]
```

2026-11-23 24 → 2026-12-05 203（+179）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b1255382785c` · [字段定义](../../DATASET.md)*
