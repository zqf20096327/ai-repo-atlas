# trafficflowhq/ohmail

⭐ 100 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**面向已有邮箱的同意优先邮件客户端，AI 助筛可选**

ohmail 是一个运行在用户已有邮箱上的邮件与日历客户端：首次来信者进入 Screener 等待用户按地址或域名决定，新闻通讯、订单与发票自动归入 News/Receipts，其余进入 Ohbox；每次决定生成可读、可撤销的规则，归档通过普通 IMAP 移动完成，设置以 JSON 消息存于邮箱内。提供桌面安装包（Linux/macOS/Windows）、手机端、浏览器版与 Docker Compose 自托管服务器；AI 建议与草稿为可选项，可用自有 API key 或本地模型。界面支持英语和德语。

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

- 首次来信筛选（Screener）：按地址或域名一次性决定，规则可读可撤销
- 归档为普通 IMAP 移动，设置以版本化 JSON 消息随邮箱携带
- AI 筛选与草稿为可选项，支持自有 API key 或本地模型
- 桌面安装包 + 浏览器版 + Docker Compose 自托管服务器

## 适用场景

- 在已有 Gmail/iCloud/Fastmail/Microsoft 365 或任意 IMAP 邮箱上使用
- 自托管邮件客户端并自行配置 AI 提供方
- 控制首次来信者的准入并自动归类新闻通讯与账单

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: ohmail is a consent-first mail client for the mailboxes you already have. People who write to you for the first tim
> L28: The desktop app is free and uses your own AI key or a local model, if you want AI at all. The builds are not code-s

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-12", "2026-12-22", "2026-12-24", "2026-12-31"]
    y-axis "stars" 95 --> 101
    line [96, 97, 98, 99, 100, 100]
```

2026-12-02 96 → 2026-12-31 100（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8caac5a534d8` · [字段定义](../../DATASET.md)*
