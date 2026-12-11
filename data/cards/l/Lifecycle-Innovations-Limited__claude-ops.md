# Lifecycle-Innovations-Limited/claude-ops

⭐ 568 · Shell · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Lifecycle-Innovations-Limited/claude-ops) · [官网](https://github.com/Lifecycle-Innovations-Limited/claude-ops/wiki) · 组织维护

**Claude Code 的业务运营插件：运维、收件箱、收入与自动化**

以 Claude Code 插件形式提供的企业运营套件：57 个 skills、21 个 agents 与后台 daemon，覆盖基础设施监控（AWS/ECS）、统一收件箱（WhatsApp/Email/Slack/Telegram）、自主 PR 合并、收入快照（Stripe/RevenueCat）、电商（Shopify）、营销（Klaviyo/Meta/GA4）与语音（Bland/ElevenLabs/Twilio）。通过 marketplace 安装或 npm 安装器跨 CLI 镜像 skills；含安全钩子（secret-scan、rm -rf 拦截）与外发消息审批门。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 71 个斜杠命令覆盖运维/商务/自动化/维护四类
- 22 个服务集成，支持 MCP 与 CLI 两种接入路径
- 预执行 shell 块 + daemon 预热使简报加载走缓存
- 统一安全钩子：secret-scan、rm -rf 拦截、main 推送告警

## 适用场景

- 在 Claude Code 中一站式查看基础设施健康与 CI 状态
- 通过统一收件箱处理 WhatsApp/Slack/Gmail 消息
- 自主合并 PR 并在构建失败时自动修复
- 汇总 Stripe/RevenueCat 收入与 Shopify 订单运营

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Claude Code Plugin
> L24: Turn Claude Code into a complete business operating system — infrastructure health, CI/CD status, unified inbox, op

## 星数曲线

```mermaid
xychart-beta
    title "Lifecycle-Innovations-Limited/claude-ops 星数(近 13 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 552 --> 569
    line [553, 554, 555, 556, 557, 562, 563, 564, 565, 566, 567, 568, 568]
```

2026-11-12 553 → 2026-12-11 568（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a575a0bcd049` · [字段定义](../../DATASET.md)*
