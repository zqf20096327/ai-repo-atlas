# GuqierMcl/MailX

⭐ 1,492 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/GuqierMcl/MailX) · [官网](https://mailxapp.com) · 个人维护 · 中文 README

**本地优先、内置 AI 助手的跨平台邮件客户端**

基于 Rust 核心 + Tauri（系统 WebView）的邮件客户端，支持多账户统一收件箱：预置 Outlook/M365 OAuth 登录及 Gmail、QQ、163 等 19 种服务的配置条目，任意 IMAP/SMTP 可手动添加，POP3 仅收信。AI 部分：内置助手跨账户筛选需回复邮件、代拟回复并整理收件箱，操作前需确认并引用来源邮件；支持 DeepL/Microsoft/Google 翻译；提供本地 MCP 服务器供外部客户端接入（默认关闭）。邮件与附件本地存储，无云端中继与遥测；另可 Docker 自托管服务器，通过端到端加密同步与桌面端共享配置。已知限制：初始同步 30 天窗口/每文件夹 1000 封，搜索仅覆盖本地内容。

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

- 内置 AI 助手筛选待回复邮件、代拟回复并引用来源消息，改动前需确认
- 本地 MCP 服务器可接入自有工具/客户端（默认关闭，权限可撤销）
- 预置 19 种邮箱服务的专属配置入口，其他 IMAP/SMTP 手动添加
- 本地优先：无 MailX 账户、云端中继与遥测，邮件渲染于隔离沙盒

## 适用场景

- 把多个邮箱（Gmail/QQ/163/自托管 Exchange 等）聚合到一个收件箱
- 让 AI 助手帮我起草回复并整理收件箱
- 在自家服务器/NAS 上自托管网页端收发邮件并与桌面端同步
- 离线也能快速检索本地缓存的邮件全文

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: The local-first, AI-native email client—lightweight, fast, and built to unite all your inboxes effortlessly.
> L29: - **Every account, one inbox** — Add as many mailboxes as you like and read them together. Gmail, iCloud, Outlook, 
> L36: - **AI native** — The built-in assistant finds what needs a reply across all accounts, drafts responses, and helps 
> L41: - **Local first** — Mail, drafts, and attachments live on your computer, with local full-text search and zero MailX

## 星数曲线

```mermaid
xychart-beta
    title "GuqierMcl/MailX 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 1508
    line [124, 177, 205, 218, 243, 279, 291, 302, 308, 314, 425, 523, 577, 598, 618, 629, 653, 739, 809, 841, 889, 906, 952, 1060, 1229, 1383, 1383]
```

2026-12-04 124 → 2027-01-02 1,383（+1,259）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4ddede8445d3` · [字段定义](../../DATASET.md)*
