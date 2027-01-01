# pantalytics/odoo-mcp-pro

⭐ 101 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/pantalytics/odoo-mcp-pro) · [官网](https://www.pantalytics.com/apps/odoo-mcp-server) · 组织维护

**让 AI 助手经 MCP 读写 Odoo ERP 业务数据的连接器**

实现 MCP 的 Odoo 连接器，将 AI 助手接入 Odoo ERP，用自然语言查询、创建、更新、导入、删除任意 Odoo 模型的记录，并暴露记录聚合、CSV 导出、报告 PDF 获取、文件上传下载等 17 个工具。提供托管版（5 分钟接入、OAuth 2.1、AES-128 加密密钥）与自托管版（pip 安装、单租户、API key 认证）。支持 Odoo 14-20，Odoo 19+ 走 JSON/2 API，旧版走 XML-RPC，自动选择协议。多租户、用户管理与管理界面位于独立的商业包。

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

- 17 个 MCP 工具覆盖记录增删改查、聚合、导出、导入与报表获取
- 支持 Odoo 14-20，JSON/2 与 XML-RPC 协议自动选择
- 无状态代理：业务数据不出 Odoo，API key AES-128 加密
- 提供托管版与自托管版两种部署方式

## 适用场景

- 用自然语言查询 Odoo 中的未付发票、报价单等业务数据
- 让 Claude/ChatGPT 直接创建线索、更新商机等记录
- 通过 AI 获取 Odoo 报表 PDF 与附件文件
- 企业把 ERP 数据接入多种 MCP 兼容 AI 工具

## 场景标签

 · 领域:企业软件/ERP 集成

## 证据(README 行号)

> L25: odoo-mcp-pro is an AI connector for Odoo that uses MCP (Model Context Protocol) -- an open standard that lets AI as
> L102: odoo-mcp-pro is an Odoo connector that implements MCP (Model Context Protocol) -- an open standard that lets AI as
> L98: **Need multi-tenant, per-user connections, OAuth, or an admin UI?** That's SaaS territory. The hosted version is fa

## 星数曲线

```mermaid
xychart-beta
    title "pantalytics/odoo-mcp-pro 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-13", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 96 --> 102
    line [97, 98, 99, 100, 101, 101]
```

2026-12-03 97 → 2027-01-01 101（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `983dabe65a5d` · [字段定义](../../DATASET.md)*
