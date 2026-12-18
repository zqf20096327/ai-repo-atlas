# pantalytics/odoo-mcp-pro

⭐ 99 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/pantalytics/odoo-mcp-pro) · [官网](https://www.pantalytics.com/apps/odoo-mcp-server) · 组织维护

**将 Claude/ChatGPT 等 AI 工具通过 MCP 连接到 Odoo ERP**

以 MCP 服务器形式实现的 Odoo ERP 连接器：暴露 record_search/get/aggregate/create/update/delete/import、CSV 导出、文件上传下载等工具，供 AI 助手按自然语言调用操作 Odoo 业务数据。支持 Odoo 14-20（新版走 JSON/2 API，旧版走 XML-RPC，自动选择）。提供托管 SaaS 版（OAuth 2.1、多租户、AES-128 密钥加密）与自托管单租户版（环境变量配置、API key 认证、无管理界面）。自托管 HTTP 模式无内置认证，需反代或网络层限制。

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

- 暴露 13 类 MCP 工具：查询、聚合、增删改、导入导出、文件上传下载
- 支持 Odoo 14-20，自动选择 JSON/2 或 XML-RPC 协议
- 无状态代理设计，不存储业务数据，Odoo 权限规则照常生效
- 托管版提供 OAuth 2.1、AES-128 密钥加密与欧洲基础设施

## 适用场景

- 用自然语言查询 Odoo 中的未付款发票、销售订单等业务数据
- 通过对话快速创建线索、更新商机字段
- 批量导出记录为 CSV 或在记录上上传附件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L24: odoo-mcp-pro is an AI connector for Odoo that uses MCP (Model Context Protocol) -- an open standard that lets AI as
> L88: odoo-mcp-pro is an Odoo connector that implements MCP (Model Context Protocol) -- an open standard that lets AI ass
> L106: **Supports Odoo 14-20** -- uses the JSON/2 API for Odoo 19+ and XML-RPC for older versions. The right protocol is 

## 星数曲线

```mermaid
xychart-beta
    title "pantalytics/odoo-mcp-pro 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-13", "2026-12-18"]
    y-axis "stars" 93 --> 100
    line [94, 95, 96, 97, 98, 99, 99]
```

2026-11-19 94 → 2026-12-18 99（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c00403cc9c44` · [字段定义](../../DATASET.md)*
