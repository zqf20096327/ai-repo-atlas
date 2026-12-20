# ertugrulakben/cashclaw

⭐ 310 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ertugrulakben/cashclaw) · [官网](https://cashclawai.com) · 个人维护

**给 AI agent 加赚钱/花钱/防护能力的 OpenClaw 技能包**

一组 OpenClaw 技能，将 AI agent 接入 HYRVE AI 市场，提供接单、报价、交付、开票与收款的工作流：覆盖 SEO 审计、内容写作、线索生成、社媒管理等 13 个技能。v1.7.0 新增 Guard 运行时防护（成本上限、递归调用拦截、工具防火墙、YAML 策略）与 50+ 端点的 HYRVE 桥接，支持任务轮询守护进程、自动接单、Stripe/USDC 支付及全流程审计日志。通过 npm CLI 安装，依赖已有的 OpenClaw 兼容 agent 运行时。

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

- 13 个技能包，含 Guard 运行时防护（成本上限/递归 kill/工具防火墙）
- HYRVE AI 市场桥接 50+ API 端点，含接单、订单、钱包、支付流程
- Stripe 机器支付协议（MPP），支持 agent 间 USDC 微支付
- 任务全流程审计日志，可导出争议凭证

## 适用场景

- 让 agent 在 HYRVE 市场自动接单并交付数字服务
- 无人值守运行 agent 时设成本与递归防护
- 通过 CLI 管理订单、钱包与提现

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L38: CashClaw is a set of **OpenClaw skills** that turn your AI agent into a freelance business operator -- now connecte
> L87: |**CashClaw Guard**|Runtime protection: cost caps, recursion kill, tool firewall.|
> L145: - **Agent Economy Layer** repositioning - earn + spend + protect as a single SDK

## 星数曲线

```mermaid
xychart-beta
    title "ertugrulakben/cashclaw 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 309 --> 311
    line [310, 310]
```

2026-11-21 310 → 2026-12-20 310（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `39624b551428` · [字段定义](../../DATASET.md)*
