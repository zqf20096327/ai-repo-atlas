# trafficflowhq/ohmail

⭐ 96 · TypeScript · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**面向个人用户的自托管同意制邮件与日历客户端，AI 可选**

ohmail 是一个以“同意优先”为原则的邮件与日历工具：首次来信进入 Screener 待用户放行，信件按会话聚合，提供新闻/收据分类、全文搜索、键盘操作与已读状态标记。邮箱经 IMAP 保持为唯一事实来源，规则存储在邮箱内的 JSON 消息中。AI 功能默认关闭，可选 Anthropic、OpenAI、OpenCode 或本地 Ollama 模型生成建议与草稿。提供桌面（AppImage/deb/rpm/dmg/exe）、iOS/Android 客户端、托管云与 Docker Compose 自托管服务器，支持 Gmail、iCloud、Fastmail、Microsoft 365 与任意 IMAP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Screener 首次来信筛选，规则可读、可撤销
- IMAP 实目录归档，规则随邮箱迁移
- 可选 AI 建议/草稿，支持本地 Ollama 或云模型
- 支持 Docker Compose 自托管与 amd64/arm64 预构建镜像

## 适用场景

- 把首次来信集中审查，按地址或域放行
- 在不换邮箱服务的前提下获得自动化整理
- 自托管服务器上管理个人邮件与日历
- 用本地模型处理邮件草稿而不用云端

## 场景标签

 · 领域:效率/邮件工具

## 证据(README 行号)

> L81: - **AI only if you want it.** Standalone Desktop uses your own Anthropic, OpenAI or OpenCode Go key, or a local mod
> L7:  In 2.0, Calendar is available in ohmail Cloud and on self-hosted servers (<code>OHMAIL_CALENDAR=1</code> by default

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-27", "2026-12-05"]
    y-axis "stars" 86 --> 97
    line [87, 88, 92, 93, 94, 93, 94, 95, 96, 96]
```

2026-11-02 87 → 2026-12-05 96（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `069de70f3e6e` · [字段定义](../../DATASET.md)*
