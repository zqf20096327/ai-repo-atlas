# Lifecycle-Innovations-Limited/claude-ops

⭐ 565 · Shell · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Lifecycle-Innovations-Limited/claude-ops) · [官网](https://github.com/Lifecycle-Innovations-Limited/claude-ops/wiki) · 组织维护

**把 Claude Code 变成业务操作系统的插件：运维、收入、收件箱一站式**

以 Claude Code 插件形式提供的业务操作面板与自动化层：57+ 技能（slash 命令）与多个专用 agent 覆盖基础设施健康（AWS 17+ 服务）、CI/CD、统一收件箱（Slack/Gmail/WhatsApp/Telegram）、自主 PR 合并与构建失败自动修复、收入快照（Stripe+RevenueCat）、电商（Shopify）、营销（Klaviyo/Meta/GA4）、语音（Twilio/Bland/ElevenLabs）与监控（Datadog/New Relic/OTEL）。后台 launchd 守护进程预取数据加速简报加载；含密钥扫描、rm -rf 拦截等安全钩子；通过安装器可同步到 Codex/Grok/Hermes 等多个 CLI。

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

- 71 个 slash 技能覆盖运维、收入、电商、营销、语音等业务面
- PR 合并后构建失败自动修复，带预算上限与单飞锁防失控
- launchd 守护进程预取简报数据，缓存加载 <3 秒
- 跨 CLI 安装器将技能镜像到 Codex/Gemini/Grok/Hermes/OpenCode

## 适用场景

- 一人/小团队用 Claude Code 管理从基础设施到收入的日常业务
- 早晨一条命令获得业务全局简报并自主处理收件箱与 PR
- 统一操作 WhatsApp/Telegram/Slack 等多渠道客户沟通

## 场景标签

`编码 Agent` `工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7: Claude Code Plugin
> L24: Turn Claude Code into a complete business operating system — infrastructure health, CI/CD status, unified inbox, op
> L218: All skills use pre-execution shell blocks (`!` fences) that gather data _before_ model context loads — zero extra 

## 星数曲线

```mermaid
xychart-beta
    title "Lifecycle-Innovations-Limited/claude-ops 星数(近 14 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03"]
    y-axis "stars" 543 --> 567
    line [547, 545, 548, 551, 553, 554, 555, 556, 557, 562, 563, 564, 565, 565]
```

2026-10-31 547 → 2026-12-03 565（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `15f063adf7f3` · [字段定义](../../DATASET.md)*
