# ucsandman/DashClaw

⭐ 321 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ucsandman/DashClaw) · [官网](https://www.dashclaw.io/) · 个人维护

**为无人值守 AI agent 提供远程审批与策略拦截的治理层**

DashClaw 在 agent「决定调用工具」与「工具实际执行」之间插入审批层：命中策略的破坏性或高成本操作被拦截并进入 Approvals 收件箱，用户可经 CLI、手机 PWA 或 Slack/Telegram 等渠道远程批准或拒绝，每条决策写入带 Ed25519 签名的账本。在 Claude Code/Codex/Hermes 钩子与 OpenClaw 网关等接入点是 fail-closed 硬拦截；裸 SDK、API 与 MCP 为协作式，需调用方遵守裁决。面向运行长时无人值守编码 agent 会话的个人开发者或小团队。Node 20+/Python 3.7+，MIT 许可可自托管。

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

- fail-closed 拦截：钩子/网关接入点在执行前取消被阻止的调用
- 远程审批：收件箱、CLI、手机 PWA 及 Slack/Teams/Telegram 等多渠道
- 带 Ed25519 签名回执与导出的可审计决策账本
- 默认开启提示注入扫描，置信度校准的打断频率

## 适用场景

- 夜间/CI 无人值守编码 agent 会话的危险命令审批
- 小团队为多个 agent 运行时统一共享策略与审计留痕
- 远程通过手机批准或拒绝 agent 的待决操作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  With a supported enforcement integration, when your AI agent (OpenClaw, Hermes, Claude Code, Codex) tries something
> L54: - **Multi-runtime.** Claude Code, Codex, Hermes, OpenClaw, MCP, Node and Python SDKs, plain REST.
> L59: At a supported enforcement seam, DashClaw is a fail-closed approval layer between an agent *deciding* to call a too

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4573907e845e` · [字段定义](../../DATASET.md)*
