# trafficflowhq/ohmail

⭐ 100 · TypeScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**面向个人用户的本地优先邮件/日历客户端，可选 AI 分拣**

ohmail 是连接现有邮箱（Gmail、iCloud、Fastmail、Microsoft 365 及任意 IMAP）的 consent-first 邮件客户端：首次来信者进入 Screener 等待用户按地址或域名决定，新闻通讯与账单自动归入 News/Receipts 分类，每次决定生成可读可撤销的规则，归档通过普通 IMAP move 完成，设置以版本化 JSON 存于邮箱内可随时迁移。提供桌面端、手机端、浏览器端与自托管服务器（Docker Compose），支持英文与德文。AI 建议与草稿为可选功能，可使用自有 API key 或本地模型。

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

- Screener 首次来信筛选，按地址或域名一次性决定并生成可撤销规则
- 设置以版本化 JSON 消息存于邮箱，多端同步且可随时离开
- AI 建议与草稿可选，支持自有 key 或本地模型
- 桌面、手机、浏览器与自托管服务器多端部署

## 适用场景

- 在现有 IMAP/Gmail/iCloud 邮箱上做同意制来信分拣
- 自托管邮件服务并保留数据可迁移性
- 无遥测的隐私优先邮件客户端

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: ohmail is a consent-first mail client for the mailboxes you already have. People who write to you for the first tim
> L47: The whole stack (for web, desktop and phone, Calendar included) runs on your own box with Docker Compose, free and 
> L91: AGPL-3.0 for the whole program: desktop, phone, web and server. The name and the icon are covered by TRADEMARK.md.

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-10", "2026-12-12", "2026-12-22", "2026-12-24", "2026-12-28"]
    y-axis "stars" 95 --> 101
    line [96, 97, 98, 99, 100, 100]
```

2026-11-29 96 → 2026-12-28 100（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7ea454d89537` · [字段定义](../../DATASET.md)*
