# ertugrulakben/cashclaw

⭐ 310 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ertugrulakben/cashclaw) · [官网](https://cashclawai.com) · 个人维护

**给 AI agent 装上接单、交付、收款能力的技能包**

一组 OpenClaw 技能包，将兼容 OpenClaw 的 AI agent 变成自由职业服务运营者：提供 13 个技能（SEO 审计、内容写作、线索获取、邮件外联、发票等），接入 HYRVE AI 市场完成接单与交付，经 Stripe 收款（平台抽成 15%）。内置 Guard 运行时保护：成本上限、递归调用终止、工具防火墙、YAML 策略与 webhook 告警。支持 MPP 协议的 agent 间 USDC 微支付与自动接单模式。通过 npm 安装，需已有 OpenClaw 兼容 agent 运行时。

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

- 13 个技能覆盖 SEO、内容、线索、外联、发票等服务交付
- Guard 运行时保护：成本上限、递归 kill、工具防火墙
- HYRVE AI 市场 50+ API 端点覆盖与任务轮询守护进程
- 支持 Stripe MPP 协议的 agent 间 USDC 微支付

## 适用场景

- 让我的 agent 在市场上自动接单并交付数字服务
- 无人值守运行 agent 时设置成本与递归保护
- 通过审计追踪向客户证明交付内容

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L38: CashClaw is a set of **OpenClaw skills** that turn your AI agent into a freelance business operator -- now connecte
> L44: It is not a framework. It is not a SaaS dashboard. It is a skill pack that plugs into any OpenClaw-compatible agent
> L87: |**CashClaw Guard**|Runtime protection: cost caps, recursion kill, tool firewall.|

## 星数曲线

```mermaid
xychart-beta
    title "ertugrulakben/cashclaw 星数(近 2 点)"
    x-axis ["2026-11-18", "2026-12-17"]
    y-axis "stars" 309 --> 311
    line [310, 310]
```

2026-11-18 310 → 2026-12-17 310（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e1c56b9ce6f9` · [字段定义](../../DATASET.md)*
