# ActiveCampaign/postmark-mcp

⭐ 65 · JavaScript · MIT · 推送 2026-11-10 · [GitHub](https://github.com/ActiveCampaign/postmark-mcp) · [官网](https://postmarkapp.com/lp/mcp) · 组织维护

**Postmark 官方 MCP 服务器：让 AI 助手收发与诊断事务邮件**

ActiveCampaign 官方提供的 Postmark MCP 服务器，以 npm 包和源码两种形式分发，向 Claude Desktop、Cursor 等 MCP 客户端暴露 24 个工具，分八类：单发/批量发信（单次最多 500 封）、模板 CRUD 与校验、发件历史检索、送达诊断（并行查询送达状态/退信/抑制清单并汇总建议）、Webhook、统计与服务器信息。通过环境变量配置 Postmark 服务器令牌，要求 Node.js v22+，默认对日志中的邮箱做部分掩码，支持工具注解（readOnlyHint/destructiveHint）供客户端区分读写操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个工具覆盖发送、模板、检索、诊断、Webhook 等八类
- diagnoseDelivery 组合多个 Postmark API 调用给出送达诊断
- MCP 工具注解区分只读与破坏性操作供客户端确认
- npm 一键安装或源码部署，含读写两组冒烟测试脚本

## 适用场景

- 在 Claude/Cursor 中用自然语言发送事务邮件
- 排查邮件未送达的原因（退信/抑制/状态）
- 通过对话管理邮件模板的增删改与校验

## 场景标签

 · 领域:开发者工具/邮件服务集成

## 证据(README 行号)

> L3: Send emails with Postmark using Claude and other MCP-compatible AI assistants.
> L10: - Exposes a Model Context Protocol (MCP) server backed by your Postmark account
> L11: - 24 tools spanning email sending (single + batch), templates (CRUD + validation), message search, delivery diagnos

## 星数曲线

```mermaid
xychart-beta
    title "ActiveCampaign/postmark-mcp 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-12-03", "2026-12-06"]
    y-axis "stars" 59 --> 66
    line [60, 63, 64, 65, 65]
```

2026-11-06 60 → 2026-12-06 65（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `763563dd41ea` · [字段定义](../../DATASET.md)*
