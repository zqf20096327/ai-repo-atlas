# trafficflowhq/ohmail

⭐ 98 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**面向个人用户的 consent-first 自动化邮件与日历客户端**

ohmail 是连接用户既有邮箱的邮件客户端：新发件人进入 Screener 待批准，新闻与收据自动分类，批准结果成为可读可撤销的规则；归档通过普通 IMAP 移动实现，设置以版本化 JSON 存在邮箱内便于迁移。支持桌面、手机、浏览器与自托管服务器，提供可选的 AI 建议与草稿（本地模型或自有 API key）。桌面构建未签名，首次启动需手动批准；iPhone 版本在欧盟尚未上架。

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

- Screener 首次发件人审批，决策转为可读可撤销规则
- AI 建议与草稿为可选项，可用本地模型或自有 key
- 设置以版本化 JSON 存于邮箱，随时可迁移离开
- 支持 Gmail/iCloud/Fastmail/Microsoft 365 及任意 IMAP 服务器

## 适用场景

- 把营销邮件、订单与发票自动归档出收件箱
- 自托管整套邮件/日历服务并自选 AI 提供方
- 在桌面与手机间同步同一邮箱的使用状态

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L22: ohmail is a consent-first mail client for the mailboxes you already have. People who write to you for the first tim
> L28: The desktop app is free and uses your own AI key or a local model, if you want AI at all. The builds are not code-s
> L47: The whole stack (for web, desktop and phone, Calendar included) runs on your own box with Docker Compose, free and 

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-27", "2026-12-10", "2026-12-12", "2026-12-20"]
    y-axis "stars" 94 --> 99
    line [95, 96, 97, 98, 98]
```

2026-11-21 95 → 2026-12-20 98（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `02c0fe75747f` · [字段定义](../../DATASET.md)*
