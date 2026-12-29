# Frihet-io/frihet-mcp

⭐ 15 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Frihet-io/frihet-mcp) · [官网](https://www.frihet.io/en/mcp) · 组织维护

**把 Frihet ERP 接入 AI 助手的 MCP 服务器（163 个操作）**

官方 MCP 服务器，将 AI 助手连接到 Frihet ERP，覆盖开票、费用、客户/CRM、报价、税务报表、银行对账、电子发票合规（VeriFactu、TicketBAI、Facturae）、HR/薪资与 POS 等业务操作，目录含 163 个规范操作、5 个税务别名和 10 个 prompt。接入方式：支持 OAuth 的客户端可直连远程 MCP 端点，或用 API key 本地运行 npm 包（需 Node 22.23.4+/24/26），另提供无账户的 demo 模式与 Google Colab 笔记本。对写操作设 confirm 确认标志，合同与工具能力以机器可读文件对外发布。使用需 Frihet 账户，一个 API key 对应一个工作区。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 163 个规范操作覆盖发票、费用、CRM、报价、税务等业务域
- 远程 MCP 端点支持 OAuth 2.1 + PKCE，浏览器登录免安装
- 写操作/对外发送需 confirm=true 记录人工决定，发票默认 draft 状态
- 为 AI agent 提供机器可读 onboarding 契约与逐工具能力元数据

## 适用场景

- 在 Claude/Cursor 等客户端里用自然语言创建和查询发票
- 准备季度税务汇总与损益报表
- 配置发票支付后触发 Webhook 通知
- 无账户时用 demo 模式体验服务端行为

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L18: An MCP server that connects your AI assistant to Frihet, the AI-native ERP for businesses of any size. Ask for invo
> L29: **Remote, one step.** Add `https://mcp.frihet.io/mcp` as a remote MCP server in any client that supports OAuth. You
> L55: |npm|Published|`@frihet/mcp-server` · `npx -y @frihet/mcp-server`|

## 星数曲线

```mermaid
xychart-beta
    title "Frihet-io/frihet-mcp 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-29"]
    y-axis "stars" 12 --> 16
    line [13, 15, 15]
```

2026-11-30 13 → 2026-12-29 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `1476d29ff106` · [字段定义](../../DATASET.md)*
