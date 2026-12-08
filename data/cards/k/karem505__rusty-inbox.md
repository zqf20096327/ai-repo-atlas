# karem505/rusty-inbox

⭐ 38 · Rust · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/karem505/rusty-inbox) · [官网](https://aboelmakarem.pro/apps/rusty-inbox) · 个人维护

**支持 IMAP/SMTP 的 Rust 原生桌面邮件客户端，带可选 AI 助手**

面向 Linux、Windows、macOS 的开源桌面邮件客户端，支持 Gmail、Fastmail、iCloud、Yahoo 及任意标准 IMAP/SMTP 服务器。Rust 邮件引擎配 Qt 6/QML 界面，收件箱按联系人、通知、新闻信分组，操作以键盘快捷键为主。0.2.0 起提供可选 AI 助手：校对、多风格改写、翻译、起草回复、摘要会话与附件、钓鱼检测，支持 ChatGPT 订阅登录或 OpenAI、Anthropic、OpenRouter、Ollama 等提供商，默认关闭需手动开启。邮件本地 SQLite 缓存，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可选 AI 助手：校对、改写、翻译、起草回复、会话/附件摘要、钓鱼检测
- 支持 ChatGPT 订阅登录（无需 API key）及 OpenAI/Anthropic/OpenRouter/Ollama
- IMAP IDLE 即时收信，Smart Inbox 按联系人与通知分组
- 本地 SQLite 缓存，无遥测，支持从 Thunderbird 一键导入

## 适用场景

- 在桌面端统一管理多个 IMAP/SMTP 邮箱账户
- 用键盘快捷键快速处理收件箱
- 让 AI 协助起草、校对和摘要邮件（可选开启）
- 从 Thunderbird 迁移账户与密码

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L10: **A fast, native email client for Linux, Windows and macOS.**
> L36: - **Optional AI assistant (new in 0.2.0).** Choose the provider and the model: sign in with your
> L45:  until you click Replace, and it is all off until you turn it on.

## 星数曲线

```mermaid
xychart-beta
    title "karem505/rusty-inbox 星数(近 17 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 16 --> 40
    line [18, 19, 20, 22, 24, 25, 26, 27, 28, 29, 30, 32, 34, 36, 37, 38, 38]
```

2026-11-08 18 → 2026-12-08 38（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b0666fb5661e` · [字段定义](../../DATASET.md)*
