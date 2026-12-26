# trafficflowhq/ohmail

⭐ 100 · TypeScript · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**面向个人用户的同意优先自托管邮件客户端，含可选 AI 助手**

ohmail 是同意优先的邮件客户端，接入用户已有邮箱：首次来信者进入 Screener 等待用户按地址或域名决定，新闻通讯与收据分别归入 News 和 Receipts，允许的发件人进入 Ohbox；每条决定为可读、可撤销的规则，归档通过 IMAP 移动完成，设置以版本化 JSON 存于邮箱便于迁移。客户端可在桌面、手机、浏览器独立运行；另有 ohmail Cloud 托管服务和 Docker Compose 自托管部署。AI 建议、草稿与筛选为可选，使用自有 API key 或本地模型。支持 Gmail、iCloud、Fastmail、Microsoft 365 及任意 IMAP 服务器，桌面构建尚未代码签名。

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

- 首次来信 Screener 筛选，规则可读可撤销
- AI 建议与草稿可选，支持自有 API key 或本地模型
- 客户端独立可用，另有托管云服务与自托管服务器部署
- 设置以版本化 JSON 随邮箱存储，可随时迁移

## 适用场景

- 自托管连接现有邮箱的邮件服务
- 控制陌生发件人进入收件箱，自动归类新闻通讯与收据
- 用本地模型获得邮件建议而不发送数据到云
- 在桌面、手机、浏览器间同步同一邮箱的使用设置

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L22: ohmail is a consent-first mail client for the mailboxes you already have. People who write to you for the first tim
> L28: The desktop app is free and uses your own AI key or a local model, if you want AI at all. The builds are not code-s
> L47: The whole stack (for web, desktop and phone, Calendar included) runs on your own box with Docker Compose, free and 

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-12", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 95 --> 101
    line [96, 97, 98, 99, 100, 100]
```

2026-11-27 96 → 2026-12-26 100（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `92c51d583ad5` · [字段定义](../../DATASET.md)*
