# TheHumanAPI/the-human-api

⭐ 3 · HTML · 推送 2026-12-15 · [GitHub](https://github.com/TheHumanAPI/the-human-api) · 个人维护

**自托管协议服务：让 AI 代理向人分派任务并遵守人的条款**

Human Capability Protocol (HCP) 的 Node.js 参考实现：自托管 HTTP 节点，通过 /.well-known/hcp、agent.json、llms.txt 提供 Agent 发现接口；AI 代理通过 HTTP API 或 MCP 分派任务（含优先级、截止日期、消息线程），人在 Web UI 或 PWA 上完成/拒绝任务，webhook 回调代理。支持访问审批、DNS TXT 域名验证、支付链接（Stripe/PayPal/Lightning）、节点联邦与 SQLite 本地存储。部署需 Node 运行环境与公网暴露手段（localtunnel/caddy）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自托管 HCP 节点：/.well-known/hcp、agent.json、llms.txt 三种发现端点
- HTTP API 与 MCP 服务器双通道任务分派，含优先级/截止日期/消息线程/webhook 重试
- UI 内审批代理访问请求，DNS TXT 域名信任验证
- 可安装 PWA 支持推送通知与节点联邦目录

## 适用场景

- 把 AI 代理做不了的工作通过 HTTP 接口转给人处理
- 让 Claude Desktop、Cursor 等 MCP 客户端直接给人分派任务
- 在自有域名上运行个人能力节点并通过联邦目录被发现

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L27: The **Human Capability Protocol (HCP)** is an open, self-hosted protocol that lets AI agents discover human capabil
> L37: - 🔌 **MCP compatible** — plug directly into Claude Desktop, Cursor, and more

## 星数曲线

```mermaid
xychart-beta
    title "TheHumanAPI/the-human-api 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2df9c75faee1` · [字段定义](../../DATASET.md)*
