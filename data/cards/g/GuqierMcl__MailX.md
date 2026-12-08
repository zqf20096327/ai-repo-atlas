# GuqierMcl/MailX

⭐ 243 · Rust · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/GuqierMcl/MailX) · [官网](https://mailxapp.com) · 个人维护 · 中文 README

**本地优先的桌面邮件客户端，内置 AI 助手整理与起草邮件**

基于 Rust + Tauri + 系统 WebView 的跨平台邮件客户端（Windows/macOS/Linux），支持多账户统一收件箱、IMAP/SMTP 收发、IMAP IDLE 推送、本地全文搜索与沙箱渲染。内置 AI 助手可跨账户找出待回复邮件、起草回复、整理收件箱，操作前征求确认；提供原位翻译（可选接入 DeepL/Microsoft/Google key）与本地 MCP 服务器供其他客户端调用。邮件、草稿与附件存于本地，无云端中转或遥测。也支持从源码构建和自托管浏览器版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 AI 助手：找待回复邮件、起草回复、整理收件箱，引用来源消息并在改动前确认
- 本地 MCP 服务器可接入自有工具/客户端，默认关闭、可撤权
- 多账户统一收件箱，Gmail/iCloud/Outlook/QQ/163 等 13 种服务自动填服务器设置
- 本地优先：邮件与附件存本地数据库，无 MailX 账户、云端中转与遥测

## 适用场景

- 把 Gmail、Outlook、QQ 邮箱等多个邮箱聚合到一个桌面客户端统一阅读
- 让 AI 助手筛选待回复邮件并生成回复草稿
- 在本地管理邮件全文搜索与归档，不经云端中转
- 通过 MCP 让本地客户端代为读取邮件和管理草稿

## 场景标签

`AI 助手` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L5: The local-first, AI-native email client—lightweight, fast, and built to unite all your inboxes effortlessly.
> L30: - **AI native** — The built-in assistant finds what needs a reply across all accounts, drafts responses, and helps 

## 星数曲线

```mermaid
xychart-beta
    title "GuqierMcl/MailX 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 8 --> 237
    line [27, 29, 47, 72, 85, 106, 114, 124, 177, 205, 218, 218]
```

2026-11-26 27 → 2026-12-08 218（+191）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `63ec15e5a7d8` · [字段定义](../../DATASET.md)*
