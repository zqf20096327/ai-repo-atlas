# pantalytics/odoo-mcp-pro

⭐ 99 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/pantalytics/odoo-mcp-pro) · [官网](https://www.pantalytics.com/apps/odoo-mcp-server) · 组织维护

**把 AI 助手接入 Odoo ERP 的 MCP 连接器，用自然语言操作业务数据**

实现 Model Context Protocol 的 Odoo 连接器，为 AI 助手暴露 record_search/create/update/delete、聚合、CSV 导出、文件上传下载等 MCP 工具，经 JSON/2（Odoo 19+）或 XML-RPC（14-18）自动选择协议访问任意 Odoo 模型。提供托管版（OAuth 2.1、AES-128 加密 API key、多租户）与自托管单租户版（env var 配置、API key 认证、无管理界面）。服务器为无状态代理，权限与业务逻辑留在 Odoo。源自 mcp-server-odoo 的 fork。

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

- 暴露 14 类 MCP 工具：搜索、增删改、聚合、导出、文件传输
- 支持 Odoo 14-20，自动选择 JSON/2 或 XML-RPC 协议
- 无状态代理设计：不存储业务数据，Odoo 权限体系生效
- 提供托管版与自托管版两种部署方式

## 适用场景

- 用自然语言查询未付发票、缺交付的销售订单等业务数据
- 对话式创建线索、联系人等记录
- 让 Claude Desktop / ChatGPT / Cursor 等工具访问公司 Odoo 实例

## 场景标签

`AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L24: odoo-mcp-pro is an AI connector for Odoo that uses MCP (Model Context Protocol) -- an open standard that lets AI as
> L88: odoo-mcp-pro is an Odoo connector that implements MCP (Model Context Protocol) -- an open standard that lets AI ass
> L106: **Supports Odoo 14-20** -- uses the JSON/2 API for Odoo 19+ and XML-RPC for older versions. The right protocol is 

## 星数曲线

```mermaid
xychart-beta
    title "pantalytics/odoo-mcp-pro 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-13", "2026-12-19"]
    y-axis "stars" 93 --> 100
    line [94, 95, 96, 97, 98, 99, 99]
```

2026-11-20 94 → 2026-12-19 99（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `116e67405c7e` · [字段定义](../../DATASET.md)*
