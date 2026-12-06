# GuqierMcl/MailX

⭐ 205 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/GuqierMcl/MailX) · [官网](https://mailxapp.com) · 个人维护 · 中文 README

**本地优先的桌面邮件客户端，内置 AI 助手与翻译**

基于 Rust 与系统 WebView 的 Tauri 桌面邮件客户端，支持聚合多个邮箱、IMAP IDLE 实时更新、本地全文搜索、富文本撰写与发送队列。内置 AI 助手可跨账户找出待回复邮件、起草回复并整理收件箱，操作前征询用户确认并引用来源邮件；翻译功能可保持排版原样。邮件、草稿与附件存储在本地，无云端中继与遥测。提供 Windows/macOS/Linux 安装包，也可用 Bun 与 Rust 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 AI 助手：查找待回复邮件、起草回复、整理收件箱，可经本地 MCP server 接入自有工具
- 聚合多邮箱：Gmail/iCloud/Outlook/Exchange/QQ/163 等开箱即用，任意 IMAP/SMTP 可手动添加
- 本地优先：邮件与附件存于本地数据库，本地全文搜索，无账户/云中继/遥测
- 隔离沙箱渲染邮件正文，远程图片默认阻止；翻译支持 DeepL/Microsoft/Google 自带密钥

## 适用场景

- 用一个收件箱统一管理多个个人或工作邮箱
- 让 AI 助手起草回复并整理堆积的收件箱
- 离线或隐私敏感环境下本地检索与阅读邮件
- 翻译外文邮件而不破坏原文排版

## 场景标签

 · 领域:桌面工具/效率软件

## 证据(README 行号)

> L5: The local-first, AI-native email client—lightweight, fast, and built to unite all your inboxes effortlessly.
> L30: - **AI native** — The built-in assistant finds what needs a reply across all accounts, drafts responses, and helps 
> L35: - **Local first** — Mail, drafts, and attachments live on your computer, with local full-text search and zero MailX

## 星数曲线

```mermaid
xychart-beta
    title "GuqierMcl/MailX 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 10 --> 222
    line [27, 29, 47, 72, 85, 106, 114, 124, 177, 205]
```

2026-11-26 27 → 2026-12-06 205（+178）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `28a9554cca14` · [字段定义](../../DATASET.md)*
