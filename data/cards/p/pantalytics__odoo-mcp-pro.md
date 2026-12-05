# pantalytics/odoo-mcp-pro

⭐ 98 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/pantalytics/odoo-mcp-pro) · [官网](https://www.pantalytics.com/apps/odoo-mcp-server) · 组织维护

**将 AI 助手接入 Odoo ERP 的 MCP 连接器，用自然语言管理业务数据**

实现 Model Context Protocol 的 Odoo 连接器，把用户的 AI 助手（Claude、ChatGPT、Cursor 等 MCP 兼容工具）接入其 Odoo ERP 实例，暴露 record_search/record_get/record_aggregate/record_create/update/delete 等一组工具供 AI 按问题调用，覆盖任意 Odoo 模型。支持 Odoo 14-20，自动选择 JSON/2 或 XML-RPC 协议。自身为无状态代理，不存储业务数据，权限沿用 Odoo 的 ACL 与 API key。提供托管版（多租户、OAuth 2.1）与自托管版（单租户、无 OAuth）。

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

- 暴露 11 个 MCP 工具：搜索、聚合、CSV 导出、批量增删改、按外部 ID 幂等导入
- 支持 Odoo 14-20，自动在 JSON/2（19+）与 XML-RPC（14-18）间切换
- 无状态代理设计，API key AES-128 加密存储且不暴露给 AI
- 托管版与开源自托管版双形态，托管含 OAuth 2.1 与自动更新

## 适用场景

- 用自然语言查询未付款发票、报价单等 Odoo 业务数据
- 通过 AI 批量创建线索、更新商机日期等记录操作
- 将 Odoo 接入 Claude/ChatGPT/Cursor 作为第二操作界面

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L24: odoo-mcp-pro is an AI connector for Odoo that uses MCP (Model Context Protocol) -- an open standard that lets AI as
> L88: odoo-mcp-pro is an Odoo connector that implements MCP (Model Context Protocol) -- an open standard that lets AI ass

## 星数曲线

```mermaid
xychart-beta
    title "pantalytics/odoo-mcp-pro 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-23", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 87 --> 99
    line [89, 88, 91, 92, 93, 94, 95, 96, 97, 98, 98]
```

2026-11-02 89 → 2026-12-05 98（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `b86fed744e64` · [字段定义](../../DATASET.md)*
