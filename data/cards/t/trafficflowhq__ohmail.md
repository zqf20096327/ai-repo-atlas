# trafficflowhq/ohmail

⭐ 99 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**面向个人用户的同意优先自动整理邮件日历客户端**

ohmail 是一个同意优先的邮件客户端，连接用户已有的邮箱（Gmail、iCloud、Fastmail、Microsoft 365 及任意 IMAP 服务器）。首次来信进入 Screener 等待用户决定，新闻通讯与收据自动分类，规则可读取可撤销，归档以普通 IMAP move 完成，设置以版本化 JSON 存于邮箱内可迁移。AI 建议与草稿为可选功能，可用自有 API key 或本地模型。提供桌面/手机客户端、ohmail Cloud 托管服务与 Docker Compose 自托管，支持英语和德文。桌面构建尚未代码签名，首次启动需手动批准。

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

- Screener 首次来信筛选：按地址或整域决定一次，生成可撤销规则
- AI 建议与草稿为可选，支持自有 API key 或本地模型
- 设置以版本化 JSON 消息存储在邮箱内，可随时离开
- 桌面、手机、浏览器及自托管服务器多端运行，支持英语与德文

## 适用场景

- 把首次来信、新闻通讯与收据自动分拣到不同文件夹
- 自托管一套连接已有邮箱的邮件与日历服务
- 在本地模型或自有 API key 下启用邮件 AI 建议

## 场景标签

 · 领域:效率/邮件与日历

## 证据(README 行号)

> L22: ohmail is a consent-first mail client for the mailboxes you already have. People who write to you for the first tim
> L28: The desktop app is free and uses your own AI key or a local model, if you want AI at all. The builds are not code-s
> L47: The whole stack (for web, desktop and phone, Calendar included) runs on your own box with Docker Compose, free and 

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-10", "2026-12-12", "2026-12-22"]
    y-axis "stars" 94 --> 100
    line [95, 96, 97, 98, 99]
```

2026-11-23 95 → 2026-12-22 99（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c3eb0f3e387d` · [字段定义](../../DATASET.md)*
