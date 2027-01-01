# ucsandman/DashClaw

⭐ 321 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ucsandman/DashClaw) · [官网](https://www.dashclaw.io/) · 个人维护

**无人值守 AI agent 的远程审批、策略拦截与决策留痕层**

在 agent 决定调用工具与工具实际执行之间插入审批层：命中策略的调用被拦截并路由到 Approvals 收件箱，用户可远程批准、拒绝或授予限时/任务范围的权限；每条决策写入带 Ed25519 签名回执的账本，并按用户裁决校准打断频率。机械式 fail-closed 拦截仅在 Claude Code/Codex/Hermes hook、OpenClaw 网关与 dashclaw_invoke 等接缝处成立，其余 SDK/API/MCP 集成为协作式，需调用方遵从裁决。面向运行数小时无人值守编码 agent 会话的个人开发者或小团队。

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

- fail-closed 拦截：Claude Code/Codex/Hermes hook 与 OpenClaw 网关可在执行前取消调用
- 远程审批收件箱与 Telegram/Discord 等远程通道
- 决策账本带 Ed25519 签名回执与可回放记录，默认开启提示注入扫描
- 决策格 allow<warn<allow_contained<require_approval<block，block 不可降级

## 适用场景

- 夜间/CI 无人值守编码 agent 运行前拦截 rm -rf、force push 等危险命令
- 不在键盘前时通过手机远程批准或拒绝 agent 的高危操作
- 小团队对多个 agent 运行时施加共享策略并留存可审计决策链

## 场景标签

 · 领域:AI 基础设施/agent 治理

## 证据(README 行号)

> L5:  With a supported enforcement integration, when your AI agent (OpenClaw, Hermes, Claude Code, Codex) tries something
> L59: At a supported enforcement seam, DashClaw is a fail-closed approval layer between an agent *deciding* to call a too
> L79: The audience is narrow on purpose: a solo developer or small team running long, **unattended** coding-agent session

## 星数曲线

```mermaid
xychart-beta
    title "ucsandman/DashClaw 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-09", "2026-12-20", "2027-01-01"]
    y-axis "stars" 317 --> 322
    line [318, 319, 320, 321, 321]
```

2026-12-02 318 → 2027-01-01 321（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `e29ab9b64c1c` · [字段定义](../../DATASET.md)*
