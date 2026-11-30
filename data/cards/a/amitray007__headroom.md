# amitray007/headroom

⭐ 88 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/amitray007/headroom) · [官网](https://headroom.theblank.club) · 个人维护

**自托管仪表盘：集中跟踪各 AI 订阅账号的额度、重置与花费**

自托管的 Web 仪表盘，聚合多个 AI 订阅账号的会话/周额度、余额、重置时间与花费，按剩余额度排序账号并给出下一个该用的账号；通过调用各提供方官方 CLI 一次性登录并在后台定时刷新，凭据以 AES-256-GCM 加密存储于自有服务器，默认只读。提供 Telegram/webhook 通知、花费统计与只读 MCP server 供 agent 查询额度。明确不提供托管版本，且 README 警告读取私有端点可能导致账号被限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每账号一面板：会话/周额度、余额、重置时间与花费单页展示
- 凭据 AES-256-GCM 加密，主密钥不入库，无托管版本
- 只读 MCP server 供 Claude Code/Codex/Cursor 等 agent 查询额度
- 内置限额预警、Telegram 通知、webhook 与花费预算

## 适用场景

- 我同时付费多个 AI 订阅，想在一个页面看剩余额度和重置时间
- 多账号分团队使用时，让工具告诉我该切到哪个账号
- 想控制 AI 订阅月度总花费并收到超额提醒

## 场景标签

 · 领域:AI 基础设施/用量监控

## 证据(README 行号)

> L7: Self-hosted dashboard for Claude, Codex, Cursor, Copilot, Grok, Antigravity and Vercel AI Gateway.
> L8: Live limits, resets, credits and spend for every account, with credentials encrypted on your own server.
> L191: Headroom has a read-only MCP server, so an agent such as Claude Code, Codex or Cursor can ask about your allowance

## 星数曲线

```mermaid
xychart-beta
    title "amitray007/headroom 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 76 --> 89
    line [77, 78, 77, 83, 84, 85, 86, 87, 88, 88]
```

2026-10-28 77 → 2026-11-30 88（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e66d20c95862` · [字段定义](../../DATASET.md)*
