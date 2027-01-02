# ucsandman/DashClaw

⭐ 321 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ucsandman/DashClaw) · [官网](https://www.dashclaw.io/) · 个人维护

**为无人值守 AI agent 提供远程审批与执行留痕的治理层**

在 agent 决定调用工具与工具实际执行之间插入治理层：拦截高风险调用并路由到审批收件箱，可通过 Slack、Telegram、电话 PWA 等渠道远程裁决，决策写入带 Ed25519 签名的账本。通过 Claude Code/Codex/Hermes 钩子与 OpenClaw 网关实现 fail-closed 机械拦截，其余集成（SDK/API/MCP）为协作式，需调用方自行遵从判定。默认规则包较窄，策略阈值与置信度校准决定打断频率。目标用户是跑数小时无人值守编码任务的个人开发者或小团队。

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

- fail-closed 钩子拦截（Claude Code/Codex/Hermes PreToolUse、OpenClaw 网关、dashclaw_invoke）
- 远程审批渠道覆盖 Slack/Teams/邮件/SMS/PagerDuty/Telegram/Discord
- 决策账本与 Ed25519 签名回执支持事后审计
- 默认开启提示注入扫描，决策格 allow<warn<allow_contained<require_approval<block

## 适用场景

- 通宵无人值守的编码 agent 会话中远程拦截危险命令
- 小团队为多个 agent 运行时配置统一策略与审计留痕
- 对 agent 自称置信度与实际结果做校准跟踪

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  With a supported enforcement integration, when your AI agent (OpenClaw, Hermes, Claude Code, Codex) tries something
> L59: At a supported enforcement seam, DashClaw is a fail-closed approval layer between an agent *deciding* to call a too
> L79: The audience is narrow on purpose: a solo developer or small team running long, **unattended** coding-agent session

## 星数曲线

```mermaid
xychart-beta
    title "ucsandman/DashClaw 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-20", "2027-01-02"]
    y-axis "stars" 317 --> 322
    line [318, 319, 320, 321, 321]
```

2026-12-03 318 → 2027-01-02 321（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1fc849689c4f` · [字段定义](../../DATASET.md)*
