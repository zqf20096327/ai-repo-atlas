# RK905/baton

⭐ 36 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/RK905/baton) · 个人维护

**为 AI agent 与团队提供可签名可验证的上下文交接**

Baton 将 Claude Code、Cursor、Copilot 等各种 agent 会话转换为带有来源引用、经过脱敏和签名的 Handoff Packet（交接包），供其他人或 agent 接手。提供 MCP server、CLI、SDK 以及支持 SSO/SCIM/RBAC、审计链与 AES-256-GCM 静态加密的开源团队服务器。本地脱敏包含 29 个 secret/PII 检测器，接收端将数据包视为不受信任的数据（fenced）进行校验和来源核对。MIT 许可，需要 Node.js 20.11+。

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

- /handoff 生成含 facts/decisions/pitfalls/open items 且带来源引用的交接包
- 29 个 secret/PII 检测器本地脱敏 + ed25519 签名
- 接收端核验完整性、复查 file:line 来源、防提示注入
- 团队服务器支持 OIDC SSO、SCIM 2.0、多租户与哈希链审计

## 适用场景

- 会话结束或换班后，让其他成员或 agent 接手上下文
- 交接前自动清除代码与日志中的密钥和 PII
- 企业内多团队按分类等级管控数据包的可见性与审计

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L95: Baton is an MCP server plus a CLI and SDKs, so it's vendor-neutral by design.
> L111: MCP tools: `handoff_create` · `handoff_redact` · `handoff_send` · `handoff_receive` · `handoff_verify` ·

## 星数曲线

```mermaid
xychart-beta
    title "RK905/baton 星数(近 6 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 35, 36, 36]
```

2026-12-06 34 → 2027-01-01 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `64f59ae6e190` · [字段定义](../../DATASET.md)*
