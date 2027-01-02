# trafficflowhq/ohmail

⭐ 101 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

** consent-first 的邮件与日历客户端，AI 整理可选**

ohmail 是面向已有邮箱的同意优先邮件客户端：首次来信者进入 Screener 由用户决定放行规则，新闻通讯与订单发票分别归入 News 和 Receipts，熟人邮件进入 Ohbox；每条决定是可读可撤销的规则，归档通过 IMAP 移动完成，设置以版本化 JSON 存储在邮箱内，可随时离开。支持桌面、手机、浏览器（官方云或自托管服务器），提供英文与德文界面及两种外观。AI 建议与草稿为可选功能，可使用自有 API key 或本地模型。桌面构建尚未代码签名，首次启动需手动批准。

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

- Screener 首次来信筛选，决定即为可读可撤销的规则
- 设置以版本化 JSON 消息存于邮箱内，可跨客户端携带
- AI 建议与草稿可选，支持自有 key 或本地模型
- 支持 Docker Compose 自托管完整栈（含日历）

## 适用场景

- 在不更换邮箱的前提下自动整理来信
- 自托管服务器上运行邮件与日历服务
- 用本地模型处理邮件筛选而不上传数据

## 场景标签

 · 领域:效率/邮件工具

## 证据(README 行号)

> L22: ohmail is a consent-first mail client for the mailboxes you already have. People who write to you for the first tim
> L28: The desktop app is free and uses your own AI key or a local model, if you want AI at all. The builds are not code-s
> L47: The whole stack (for web, desktop and phone, Calendar included) runs on your own box with Docker Compose, free and 

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-22", "2026-12-24", "2027-01-01", "2027-01-02"]
    y-axis "stars" 95 --> 101
    line [96, 97, 98, 99, 100, 99, 99]
```

2026-12-04 96 → 2027-01-02 99（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a56539187e2a` · [字段定义](../../DATASET.md)*
