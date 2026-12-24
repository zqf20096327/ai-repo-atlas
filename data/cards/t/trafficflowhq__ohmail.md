# trafficflowhq/ohmail

⭐ 100 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**面向个人用户的同意优先邮件客户端，可选 AI 过滤与草稿**

ohmail 是连接既有邮箱的同意优先邮件与日历客户端：首次来信进入 Screener 等用户决定，订阅与账单分别归入 News 与 Receipts，同意的发件人进入 Ohbox；每次决定都是可读可撤销的规则，归档为普通 IMAP 移动，设置以版本化 JSON 存在邮箱内。桌面与手机客户端可独立使用，也提供浏览器版、官方付费云 ohmail.app 与自托管服务器（Docker Compose），支持英德双语与两种界面外观；AI 建议与草稿为可选功能，可用自有 API key 或本地模型。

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

- Screener 首次来信筛选，决定即规则且可读可撤销
- 设置以版本化 JSON 存于邮箱内，随时可离开
- 可选 AI 助手，支持自有 key 或本地模型
- 桌面/手机/浏览器/自托管服务器多端运行

## 适用场景

- 管理个人 Gmail、iCloud、Fastmail、Microsoft 365 或 IMAP 邮箱
- 自托管一套连接自己邮箱的邮件与日历服务
- 减少订阅邮件与账单对收件箱的干扰
- 在希望使用 AI 时用本地模型生成邮件草稿

## 场景标签

 · 领域:效率/个人通信工具

## 证据(README 行号)

> L22: ohmail is a consent-first mail client for the mailboxes you already have. People who write to you for the first tim
> L28: The desktop app is free and uses your own AI key or a local model, if you want AI at all. The builds are not code-s

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-10", "2026-12-12", "2026-12-22", "2026-12-24"]
    y-axis "stars" 94 --> 101
    line [95, 96, 97, 98, 99, 100]
```

2026-11-25 95 → 2026-12-24 100（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4869371ebf52` · [字段定义](../../DATASET.md)*
