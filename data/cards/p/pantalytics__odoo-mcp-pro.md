# pantalytics/odoo-mcp-pro

⭐ 100 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/pantalytics/odoo-mcp-pro) · [官网](https://www.pantalytics.com/apps/odoo-mcp-server) · 组织维护

**让 AI 助手通过自然语言操作 Odoo ERP 数据的 MCP 连接器**

实现 MCP 协议的 Odoo ERP 连接器，把 Claude、ChatGPT、Cursor 等 MCP 兼容 AI 工具接入 Odoo，用自然语言查询、创建、更新、删除任意 Odoo 模型的记录。暴露 record_search、record_aggregate、record_import、file_upload、report_get 等 17 个工具；支持 Odoo 14-20，自动选择 JSON/2 或 XML-RPC 协议。服务器为无状态代理，不存储业务数据，API key 用 AES-128 加密。提供托管版（OAuth 2.1、多租户）与自托管版（单租户、API key 认证、pip 安装）。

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

- 17 个 MCP 工具覆盖 Odoo 任意模型的搜索、聚合、增删改、CSV 导出与幂等导入
- 支持 Odoo 14-20，自动选择 JSON/2（19+）或 XML-RPC（14-18）协议
- 无状态代理设计，API key AES-128 加密，权限遵循 Odoo 用户的 ACL 与记录规则
- 文件上传/下载与报告 PDF 获取不经过 AI 传输字节

## 适用场景

- 用自然语言查询未付款发票、报价单等 Odoo 业务数据
- 对话中快速创建线索、更新商机、批量管理记录
- 将 Odoo 报表（报价单、发票）作为 PDF 提供给 AI 会话
- 为 Odoo 实施服务商向客户提供 AI 接入能力

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L24: odoo-mcp-pro is an AI connector for Odoo that uses MCP (Model Context Protocol) -- an open standard that lets AI as
> L101: odoo-mcp-pro is an Odoo connector that implements MCP (Model Context Protocol) -- an open standard that lets AI as

## 星数曲线

```mermaid
xychart-beta
    title "pantalytics/odoo-mcp-pro 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-13", "2026-12-24", "2026-12-25"]
    y-axis "stars" 94 --> 101
    line [95, 96, 97, 98, 99, 100, 100]
```

2026-11-26 95 → 2026-12-25 100（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6d7c83f9cec8` · [字段定义](../../DATASET.md)*
