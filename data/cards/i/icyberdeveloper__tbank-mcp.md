# icyberdeveloper/tbank-mcp

⭐ 66 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/icyberdeveloper/tbank-mcp) · 个人维护

**把 T-Bank 银行账户接入 MCP 客户端的服务器**

非官方的 T-Bank（原 Tinkoff）手机银行 MCP 服务器，以 Python 包分发，提供 91 个工具覆盖账户/卡片查询、转账与账单支付、杂货下单、电影/演出票务、火车/机票与酒店搜索预订、消息和投资组合等。通过 tbank 路由 skill 组织 10 个垂直 skill；登录密码/PIN 通过本地 CLI 或环境变量输入，不进入 LLM 上下文；内置固定 SHA-256 的俄罗斯可信根 CA 证书包。支付确认依赖 MCP elicitation，不支持该机制的客户端拒绝执行资金操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 91 个工具覆盖账户、支付、票务、旅行、杂货、投资等垂直场景
- 密码/PIN 经本地 CLI 或环境变量登录，不进入模型上下文
- 内置固定 SHA-256 的俄罗斯可信根 CA 证书与证书包生成机制
- 支付确认使用 MCP elicitation 按钮校验金额

## 适用场景

- 在 Claude Code 里用自然语言查询账户和操作记录
- 通过对话完成转账、账单支付并确认金额
- 让 agent 代为下单杂货、电影票或火车/机票

## 场景标签

 · 领域:金融/银行 API 客户端

## 证据(README 行号)

> L3: **T-Bank (Т-Банк) MCP** — mobile banking API server for Claude Code, Codex, ChatGPT, and other MCP-capable agents.
> L14: - **91 tools**: accounts, cards, documents, operations, grocery ordering, cinema and
> L61: claude mcp add tbank -- tbank-mcp

## 星数曲线

```mermaid
xychart-beta
    title "icyberdeveloper/tbank-mcp 星数(近 14 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16"]
    y-axis "stars" 55 --> 68
    line [57, 58, 57, 56, 57, 58, 59, 60, 61, 63, 65, 67, 66, 66]
```

2026-11-17 57 → 2026-12-16 66（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `6b8fbf402edb` · [字段定义](../../DATASET.md)*
