# DojoCodingLabs/hermit

⭐ 21 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/DojoCodingLabs/hermit) · [官网](https://joinhermit.com) · 组织维护

**运行在 Android 手机上的本地开源 AI 代理，隐私优先**

Hermit 是一个完全运行在 Android 手机上的开源 AI 代理：使用 BotPsy-0.8B（4-bit，约 530 MB）本地推理，通过一套 harness（原生工具格式、路由器强制调用、参数校验、逐步检查）提升小模型任务成功率（盲测集 73 到 93）。代理可回复 WhatsApp、处理邮件、设置提醒、管理日历、自动填充登录，并支持测试网钱包支付；所有操作经策略引擎审核并由用户指纹批准，活动日志签名链式存储。项目处于 pre-alpha 阶段，目前仅在一台手机上调试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 模型与数据完全本地运行，无遥测、无服务器、无账号
- harness 使同一 BotPsy-0.8B 文件在盲测集任务成功率从 73 提升到 93
- 策略引擎决定每个技能调用，操作需指纹批准，日志签名并哈希链
- 支持英语和西班牙语的离线聊天、记忆、提醒与日历

## 适用场景

- 在手机上离线使用 AI 助手管理消息、邮件与日程
- 不希望对话数据离开手机的用户
- 让代理代为回复 WhatsApp 并经指纹确认发送

## 场景标签

`AI 助手` `推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L13:  The AI agent that lives on your phone, and nowhere else.
> L15:  The model runs on your Android phone. Your memories stay there, encrypted.
> L41:  It answers your WhatsApp, works your inbox, sets reminders, adds events, fills logins from its vault and pays on a
> L154: **You need:** Node.js 24, from 24.9 (`.nvmrc` picks it), and pnpm through Corepack. Node 25 and later don't includ

## 星数曲线

```mermaid
xychart-beta
    title "DojoCodingLabs/hermit 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-25"]
    y-axis "stars" 11 --> 22
    line [12, 14, 20, 21, 21]
```

2026-11-27 12 → 2026-12-25 21（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0c37194a62e8` · [字段定义](../../DATASET.md)*
