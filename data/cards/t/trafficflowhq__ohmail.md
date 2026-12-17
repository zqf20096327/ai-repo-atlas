# trafficflowhq/ohmail

⭐ 98 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/trafficflowhq/ohmail) · [官网](https://ohmail.app) · 组织维护

**自主可控邮箱的自动化邮件/日历客户端，AI 筛选可选**

连接用户已有邮箱（Gmail、iCloud、Fastmail、Microsoft 365 及任意 IMAP）的邮件与日历工具，核心机制包括首次发件人待审的 Screener、新闻/收据分类、对话视图、即时搜索、键盘操作，并以真实 IMAP 移动和存于邮箱内的规则保持数据归属。AI（云端或经 Ollama 本地模型）仅在用户开启时提供建议与草稿，不替代用户决策。提供 Cloud 托管、Docker Compose 自托管与桌面/移动客户端，AGPL-3.0 许可。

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

- Screener 首次发件人按地址/域名一次决定，规则存于邮箱本身
- AI 建议/草稿可选：自有 API key 或经 Ollama 本地模型
- 真实 IMAP 移动到少量普通文件夹，设置以版本化 JSON 存在邮箱中
- 默认拦截追踪像素、伪装企业身份邮件直接入 Spam，无遥测

## 适用场景

- 自托管一套连接现有 IMAP 邮箱的隐私邮件客户端
- 用首次发件人筛选机制控制谁能进入收件箱
- 在桌面、手机与自托管服务器间同步使用同一邮箱的规则

## 场景标签

 · 领域:效率/邮件工具

## 证据(README 行号)

> L81: - **AI only if you want it.** Standalone Desktop uses your own Anthropic, OpenAI or OpenCode Go key, or a local mod
> L96: Gmail, iCloud, Fastmail, Microsoft 365 and any IMAP server. Gmail and iCloud connect with an app password. Microsof

## 星数曲线

```mermaid
xychart-beta
    title "trafficflowhq/ohmail 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-27", "2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 93 --> 99
    line [94, 95, 96, 97, 98, 98]
```

2026-11-18 94 → 2026-12-17 98（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `afe6c5555622` · [字段定义](../../DATASET.md)*
