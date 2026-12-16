# GuqierMcl/MailX

⭐ 523 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/GuqierMcl/MailX) · [官网](https://mailxapp.com) · 组织维护 · 中文 README

**本地优先的 AI 原生桌面邮件客户端：统一收件箱与 AI 助手**

基于 Rust 核心 + 系统 WebView（Tauri/React）的跨平台邮件客户端，支持添加多个邮箱并统一阅读（Gmail、iCloud、Outlook、Microsoft 365、自托管 Exchange、QQ 邮箱、163 等开箱即用，其他 IMAP/SMTP 可手动添加，POP3 仅收信）。内置 AI 助手可跨账户发现待回复邮件、起草回复、整理收件箱，操作有解释并引用来源邮件；提供原地翻译（自带或用户自有 DeepL/Microsoft/Google key）、本地全文检索、沙箱渲染与远程图片默认拦截。数据存本地，无 MailX 账户、云中继或遥测；另可自托管 MailX Server 在浏览器中使用，支持多用户、OIDC 与远程 MCP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 AI 助手：发现待回复、起草回复、整理收件箱，引用来源并先确认再操作
- 本地 MCP 服务器可接入自有工具/客户端，远程 MCP 可选（自托管）
- 统一收件箱：OAuth/密码接入 13 种已测试邮箱，任意 IMAP/SMTP 可手动添加
- 本地优先：数据存本机，密码入系统钥匙串，支持 WebDAV/S3/Gist 等端到端加密同步

## 适用场景

- 把 Gmail/Outlook/QQ 等多个邮箱收进一个收件箱统一管理
- 让 AI 助手起草回复并协助整理收件箱
- 在本地沙箱环境安全阅读邮件、按需放行远程图片
- 自托管服务器供多用户在浏览器中收发邮件

## 场景标签

 · 领域:桌面工具/邮件客户端

## 证据(README 行号)

> L5: The local-first, AI-native email client—lightweight, fast, and built to unite all your inboxes effortlessly.
> L36: - **AI native** — The built-in assistant finds what needs a reply across all accounts, drafts responses, and helps 
> L41: - **Local first** — Mail, drafts, and attachments live on your computer, with local full-text search and zero MailX

## 星数曲线

```mermaid
xychart-beta
    title "GuqierMcl/MailX 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 464
    line [27, 29, 47, 72, 85, 106, 114, 124, 177, 205, 218, 243, 279, 291, 302, 308, 314, 425]
```

2026-11-26 27 → 2026-12-16 425（+398）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `f47b540f483f` · [字段定义](../../DATASET.md)*
