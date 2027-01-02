# trafficflowhq/ohmail

⭐ 101 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**自托管邮件客户端：首触发件需同意筛选，AI 可选**

ohmail 是面向已有邮箱的 consent-first 邮件客户端：首次来信者进入 Screener，由用户按地址或域名一次性决定；营销邮件归入 News 与 Receipts，已同意的发件人进入 Ohbox。每项决定均为可读取、可撤销的规则，归档通过 IMAP move 完成，设置以版本化 JSON 存于邮箱内便于迁移。支持桌面端、手机端、浏览器端与自托管服务器，英文与德文界面，AI 建议与草稿为可选项，可用自有 API key 或本地模型。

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

- Screener 首触筛选，按地址或域名生成可撤销规则
- 归档为普通 IMAP move，设置以 JSON 存于邮箱内可迁移
- AI 建议/草稿可选，支持自有 key 或本地模型
- Docker Compose 自托管完整栈（含 Calendar）

## 适用场景

- 把首次来信和营销邮件分流，减少收件箱打扰
- 在自有服务器上运行带邮件与日历的私有云
- 在多个客户端间同步以邮箱为载体的设置

## 场景标签

 · 领域:效率/邮件与日历工具

## 证据(README 行号)

> L22: ohmail is a consent-first mail client for the mailboxes you already have. People who write to you for the first tim
> L28: The desktop app is free and uses your own AI key or a local model, if you want AI at all. The builds are not code-s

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `91f6bc8fd0cc` · [字段定义](../../DATASET.md)*
