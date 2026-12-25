# dsers/dsers-mcp-server

⭐ 23 · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/dsers/dsers-mcp-server) · [官网](https://smithery.ai/servers/dsers/mcp-server) · 组织维护 · 中文 README

**DSers 官方 MCP 服务器：让 AI 助手代管铺货与订单**

DSers 官方提供的远程 MCP 服务器文档与元数据仓库（不含后端源码），服务端点为 https://ai.dsers.com/mcp，仅支持 Streamable HTTP。面向使用 MCP 客户端（Claude Code、Codex CLI、ChatGPT 等）的跨境电商卖家：通过 60 个工具覆盖供应商商品搜索（AliExpress/Alibaba/1688）、上架编辑与发布（Shopify/Wix/WooCommerce/TikTok Shop）、订单下单与履约、物流跟踪。采用 OAuth 2.1 + PKCE 认证，工具按角色与 scope 过滤，写入类操作带所有权检查与危险调用确认机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60 个工具覆盖选品、上架、订单、履约、物流跟踪全流程
- OAuth 2.1 + PKCE 认证，工具按角色与 scope 过滤
- 安全模型：read/write/dangerous 分级，危险调用需显式确认
- 结构化错误码区分重授权、权限缺失、套餐限制、速率限制等

## 适用场景

- 在 Claude Code 或 ChatGPT 里搜索供应商商品并发布到店铺
- 通过 AI 助手批量管理订单、下单与履约
- 跟踪包裹物流并处理供应商商品变更通知

## 场景标签

 · 领域:电商/自动化

## 证据(README 行号)

> L3: Official DSers MCP for AliExpress dropshipping, product sourcing, and order fulfillment. Discover products across Al
> L13: The service uses Streamable HTTP and does not provide a local stdio server.
> L29: The current service exposes 60 tools grouped around:

## 星数曲线

```mermaid
xychart-beta
    title "dsers/dsers-mcp-server 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-15", "2026-12-16", "2026-12-25"]
    y-axis "stars" 19 --> 24
    line [20, 22, 23, 23]
```

2026-11-26 20 → 2026-12-25 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f5b867e68b34` · [字段定义](../../DATASET.md)*
