# pantalytics/odoo-mcp-pro

⭐ 100 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/pantalytics/odoo-mcp-pro) · [官网](https://www.pantalytics.com/apps/odoo-mcp-server) · 组织维护

**把 Claude、ChatGPT 等 AI 工具接入 Odoo ERP 的 MCP 连接器**

实现 MCP 协议的 Odoo ERP 连接器，暴露 record_search/create/update/delete、聚合、CSV 导出、文件上传、PDF 报告等约 20 个工具，使 Claude、ChatGPT、Cursor 等 MCP 兼容客户端能以自然语言查询和操作 Odoo 业务数据。支持 Odoo 14-20（19+ 用 JSON/2，旧版 XML-RPC，自动选择）。提供托管版（OAuth 2.1、AES-128 密钥加密）与自托管版（单租户、API key 认证、pip 安装）。托管多租户等特性在独立商业包中，遵循 open-core 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 20 个 MCP 工具覆盖 Odoo 全模型搜索、增删改、聚合与导出
- 支持 Odoo 14-20，JSON/2 与 XML-RPC 协议自动选择
- 无状态代理设计，业务数据不落盘，文件字节不经 AI 中转
- 提供托管版与自托管版两种部署方式

## 适用场景

- 用自然语言查询未付款发票、销售订单等 Odoo 业务数据
- 通过对话创建线索、更新商机等 CRM 记录
- 让 AI 助手批量导出或导入 Odoo 记录

## 场景标签

 · 领域:企业软件/ERP 集成

## 证据(README 行号)

> L24: odoo-mcp-pro is an AI connector for Odoo that uses MCP (Model Context Protocol) -- an open standard that lets AI as
> L101: odoo-mcp-pro is an Odoo connector that implements MCP (Model Context Protocol) -- an open standard that lets AI as
> L97: **Need multi-tenant, per-user connections, OAuth, or an admin UI?** That's SaaS territory. The hosted version is fa

## 星数曲线

```mermaid
xychart-beta
    title "pantalytics/odoo-mcp-pro 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-13", "2026-12-24", "2026-12-26"]
    y-axis "stars" 95 --> 101
    line [96, 97, 98, 99, 100, 100]
```

2026-11-27 96 → 2026-12-26 100（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e385d01fe761` · [字段定义](../../DATASET.md)*
