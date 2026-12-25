# trafficflowhq/ohmail

⭐ 100 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**同意优先的邮件日历工具：自动分拣已有邮箱**

面向已有 IMAP 邮箱的 consent-first 邮件客户端与日历：首次来信者进入 Screener，由用户决定放行规则（按地址或域名），新闻、订单、收据分别归档，规则可读可撤销，归档通过普通 IMAP move 完成，设置以版本化 JSON 消息存在邮箱内可带走。提供桌面/手机客户端（Linux/macOS/Windows/iOS/Android）、浏览器 Demo 与 Docker Compose 自托管服务端，支持 Gmail、iCloud、Fastmail、Microsoft 365 及任意 IMAP。AI 建议与草稿为可选项，可使用自有 API key 或本地模型。商业版为托管的 ohmail Cloud 付费服务（同源码），另有 AGPL-3.0 开源主体。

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

- Screener 首次来信筛选，规则可读可撤销，归档为普通 IMAP move
- 设置以版本化 JSON 存于邮箱，客户端/云/自托管之间可迁移
- AI 建议与草稿为可选功能，支持自有 API key 或本地模型
- 桌面安装包、移动端与 Docker Compose 自托管多端形态

## 适用场景

- 用自己的 Gmail/IMAP 邮箱做首次来信筛选与自动归档
- 在自己服务器上 Docker Compose 自托管邮件/日历服务
- 搭配本地模型获得可选的 AI 邮件建议与草稿

## 场景标签

 · 领域:效率/邮件日历工具

## 证据(README 行号)

> L22: ohmail is a consent-first mail client for the mailboxes you already have. People who write to you for the first tim
> L28: The desktop app is free and uses your own AI key or a local model, if you want AI at all. The builds are not code-s

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-10", "2026-12-12", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 94 --> 101
    line [95, 96, 97, 98, 99, 100, 100]
```

2026-11-26 95 → 2026-12-25 100（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8a1ee019c334` · [字段定义](../../DATASET.md)*
