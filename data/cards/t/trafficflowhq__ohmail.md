# trafficflowhq/ohmail

⭐ 99 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**同意优先的自托管邮件与日历客户端，AI 筛选可选**

面向已有邮箱的 consent-first 邮件客户端：新联系人进入 Screener 由用户一次性决定（按地址或域名），新闻通讯与账单分入 News/Receipts，放行的发件人进入 Ohbox；每条决定是可读可撤销的规则，归档为普通 IMAP move，设置以版本化 JSON 消息存在邮箱内可带走。桌面端、手机端、浏览器端均可使用，支持 Gmail、iCloud、Fastmail、Microsoft 365 及任意 IMAP 服务器；AI 建议与草稿为可选项，可用自有 API key 或本地模型，或使用官方付费托管服务 ohmail Cloud。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Screener 一次性决定 + 可读可撤销规则
- 设置以版本化 JSON 存于邮箱内，可随时离开
- AI 功能可选：自有 API key 或本地模型
- 支持 Docker Compose 自托管整套服务

## 适用场景

- 把新联系人筛选、新闻通讯归档自动化，同时保留控制权
- 在自有服务器上托管邮件客户端而不锁定数据
- 用本地模型提供邮件 AI 辅助而不上云

## 场景标签

 · 领域:邮件/办公效率工具

## 证据(README 行号)

> L22: ohmail is a consent-first mail client for the mailboxes you already have. People who write to you for the first tim
> L28: The desktop app is free and uses your own AI key or a local model, if you want AI at all. The builds are not code-s

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-10", "2026-12-12", "2026-12-22", "2026-12-23"]
    y-axis "stars" 94 --> 100
    line [95, 96, 97, 98, 99, 99]
```

2026-11-24 95 → 2026-12-23 99（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bc1585c35211` · [字段定义](../../DATASET.md)*
