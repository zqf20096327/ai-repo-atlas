# trafficflowhq/ohmail

⭐ 100 · TypeScript · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**面向现有邮箱的 consent-first 自动整理邮件日历客户端，可选 AI**

ohmail 是一个以同意优先为原则的邮件客户端，连接用户已有邮箱：新联系人进入 Screener 待用户一次性决定（按地址或整个域名），新闻通讯与账单自动归入 News/Receipts，同意的联系人进入 Ohbox。所有决定是可读可撤销的规则，归档通过 IMAP move 完成，设置以版本化 JSON 消息存在邮箱内可随邮箱迁移。桌面端可选 AI 建议与草稿（自带 key 或本地模型），支持英文与德文。提供桌面/手机客户端、托管云服务与 Docker Compose 自托管服务器；iOS 欧洲区暂不可用，桌面构建尚未代码签名。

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

- Screener 首次来信筛选，决定转为可读可撤销规则
- 设置以版本化 JSON 存于邮箱内，客户端间同步且可随时离开
- AI 建议与草稿为可选，支持自带 key 或本地模型
- 支持 Gmail、iCloud、Fastmail、Microsoft 365 及任意 IMAP 服务器

## 适用场景

- 把现有邮箱接入自动分类整理的客户端，摆脱手动归档
- 自托管一套连接自有邮箱的邮件与日历服务
- 隐私优先场景下用本地模型做邮件 AI 辅助

## 场景标签

 · 领域:效率/通信工具

## 证据(README 行号)

> L22: ohmail is a consent-first mail client for the mailboxes you already have. People who write to you for the first tim
> L28: The desktop app is free and uses your own AI key or a local model, if you want AI at all. The builds are not code-s
> L47: The whole stack (for web, desktop and phone, Calendar included) runs on your own box with Docker Compose, free and 

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-10", "2026-12-12", "2026-12-22", "2026-12-24", "2026-12-27"]
    y-axis "stars" 95 --> 101
    line [96, 97, 98, 99, 100, 100]
```

2026-11-28 96 → 2026-12-27 100（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `63774e2ce575` · [字段定义](../../DATASET.md)*
