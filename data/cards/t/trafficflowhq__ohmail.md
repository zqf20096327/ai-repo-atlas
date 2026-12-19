# trafficflowhq/ohmail

⭐ 98 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**面向个人用户的同意优先邮件客户端，AI 分拣可选**

ohmail 是一款 consent-first 邮件客户端，连接用户已有邮箱（Gmail、iCloud、Fastmail、Microsoft 365 及任意 IMAP）。首次来信进入 Screener 由用户逐地址或整域决定，通讯/订单/账单归入 News 与 Receipts，允许的发件人进入 Ohbox；每次决定是可读取可撤销的规则，归档为普通 IMAP move，设置以版本化 JSON 存于邮箱内。AI 建议与草稿为可选项，可使用自有 API key 或本地模型。桌面端提供 Linux/macOS/Windows 安装包，另有 Docker Compose 自托管服务端与托管云服务。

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

- Screener 逐地址/整域同意机制，规则可读取可撤销
- AI 建议与草稿可选，支持自有 API key 或本地模型
- 设置以版本化 JSON 消息存于邮箱内，可随时迁移离开
- 桌面/手机/浏览器/自托管多端可用，支持英文与德文

## 适用场景

- 对首次来信逐个批准或拦截的收件箱管理
- 在自托管服务器上运行带可选 AI 的邮件服务
- 在本地模型上获得邮件建议与草稿而不连云

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L22: ohmail is a consent-first mail client for the mailboxes you already have. People who write to you for the first tim
> L28: The desktop app is free and uses your own AI key or a local model, if you want AI at all. The builds are not code-s

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-12-10", "2026-12-12", "2026-12-19"]
    y-axis "stars" 94 --> 99
    line [95, 96, 97, 98, 98]
```

2026-11-20 95 → 2026-12-19 98（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f7fea286e9ec` · [字段定义](../../DATASET.md)*
