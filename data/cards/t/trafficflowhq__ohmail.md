# trafficflowhq/ohmail

⭐ 100 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**自托管邮件客户端：先征得同意再自动整理收件与日程**

面向已有邮箱的 consent-first 邮件客户端：首次来信者先进入 Screener，用户按地址或域名一次性决定；订阅、订单、发票自动归入 News 和 Receipts；每个决定都是可读可撤销的规则，归档为普通 IMAP 移动，设置以版本化 JSON 存于邮箱内可随身带走。桌面、手机、浏览器、托管云与自托管服务器均可运行，支持英德双语与两种界面；AI 建议与草稿为可选项，可用自己的 API key 或本地模型。未签署代码签名，首次启动需手动批准。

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

- Screener 首次来信筛选，按地址或域名一次决定，规则可读可撤销
- 设置以版本化 JSON 消息存于邮箱，换客户端/服务器可带走
- 支持 Gmail、iCloud、Fastmail、Microsoft 365 与任意 IMAP 服务器
- AI 为可选项：用自有 key 或本地模型；桌面版默认不启用 AI

## 适用场景

- 统一管理已有的多个邮箱并自动分类来信
- 自托管服务器上掌控自己的邮件数据与隐私
- 用本地模型做邮件筛选与草稿而不依赖云端 AI

## 场景标签

`工作流自动化` · 领域:效率与自动化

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7c0cd5e7d515` · [字段定义](../../DATASET.md)*
