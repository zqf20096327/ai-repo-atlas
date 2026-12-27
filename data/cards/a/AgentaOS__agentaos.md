# AgentaOS/agentaos

⭐ 11 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/AgentaOS/agentaos) · [官网](https://agentaos.ai) · 组织维护

**为 AI agent 提供收款、订阅与税务发票的 MoR 服务**

AgentaOS 以 merchant of record 身份作为法律卖方销售产品：代收卡与银行转账付款、按买家所在地收取 VAT、开具发票与收据，并向开发者银行账户打款。账户功能包括订阅（试用/换档/额度）、折扣码、买家链接结账、可嵌入页面的结账组件、Webhook 与客户列表。接入方式有 TypeScript SDK、Next.js 路由、Better Auth 插件、agenta CLI，以及含 31 个工具的 MCP server 与 Claude Code 插件，供 AI agent 直接完成建品与收款配置。测试模式起步，验证企业后可收款；agent 钱包与平台功能处于私测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 merchant of record 身份承担 VAT、发票与拒付
- 提供 SDK、CLI、可嵌入结账与 Webhook
- MCP server 含 31 个工具，Claude Code 插件一键安装
- agent 钱包采用门限签名，无单方持有完整密钥

## 适用场景

- 为我的 AI 应用接入收款与订阅
- 让 Claude Code 等 agent 帮我配置产品与结账
- 在自己网页内嵌结账并自动处理 VAT 发票

## 场景标签

 · 领域:支付/商业化基础设施

## 证据(README 行号)

> L5: AgentaOS is a merchant of record for AI agents: your agent (Claude, ChatGPT, Cursor) sets up products, checkout link
> L61: The Claude Code plugin gives your coding agent the AgentaOS tools and a guide to the integration patterns:
> L70: Other MCP clients can run the MCP server from the `agentaos` package. It has 31 tools, the same operations as the C

## 星数曲线

```mermaid
xychart-beta
    title "AgentaOS/agentaos 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-26", "2026-12-27"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-07 10 → 2026-12-27 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b1fbf4f8c47b` · [字段定义](../../DATASET.md)*
