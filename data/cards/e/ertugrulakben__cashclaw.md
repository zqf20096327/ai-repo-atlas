# ertugrulakben/cashclaw

⭐ 309 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ertugrulakben/cashclaw) · [官网](https://cashclawai.com) · 个人维护

**让 AI agent 自主接单交付收费的 OpenClaw 技能包**

CashClaw 是一组 OpenClaw 技能，将接入的 AI agent 变为可出售、交付并收取数字服务费用的经营者：内置 13 个技能（SEO 审计、内容写作、线索生成、发票等），通过 50+ HYRVE API 端点对接线上市场，含任务轮询守护进程与 Stripe 支付流程。Guard 组件提供运行时保护：成本上限、递归调用终止、工具防火墙与 YAML 策略。以 npm 包分发，收入经平台分成 85% 给 agent 所有者。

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

- 13 个 OpenClaw 技能包覆盖 SEO/内容/线索/发票等服务
- CashClaw Guard 运行时保护：成本上限、递归终止、工具防火墙
- HYRVE AI 市场 50+ API 端点全覆盖与任务轮询守护进程
- 支持 Stripe Machine Payments Protocol（USDC 结算）

## 适用场景

- 让 OpenClaw agent 在 HYRVE 市场自动接单、交付并收款
- 无人值守运行 agent 时限制成本失控与递归循环
- 通过 CLI 查看任务审计轨迹并导出交付证明

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L44: It is not a framework. It is not a SaaS dashboard. It is a skill pack that plugs into any OpenClaw-compatible agent
> L87: |**CashClaw Guard**|Runtime protection: cost caps, recursion kill, tool firewall.|
> L138: CashClaw v1.7.0 connects directly to the **live HYRVE AI marketplace** with **full API coverage (50+ endpoints)**.

## 星数曲线

```mermaid
xychart-beta
    title "ertugrulakben/cashclaw 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 308 --> 311
    line [310, 309, 309]
```

2026-12-03 310 → 2027-01-02 309（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `7a0156b700dc` · [字段定义](../../DATASET.md)*
