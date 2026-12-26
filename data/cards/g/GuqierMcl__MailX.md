# GuqierMcl/MailX

⭐ 889 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/GuqierMcl/MailX) · [官网](https://mailxapp.com) · 组织维护 · 中文 README

**本地优先的 AI 邮件客户端：统一收件箱并内置助手**

基于 Rust 核心 + Tauri/系统 WebView 的桌面邮件客户端，支持多账户统一收件箱、IMAP/SMTP/POP3 接入、IMAP IDLE 推送、富文本撰写、发送队列与撤销重试。内置 AI 助手可跨账户找待回复邮件、起草回复、整理收件箱，行动附带说明并引用来源邮件；通过本地 MCP 服务器可接入外部客户端。邮件/草稿/附件存本地，无账户、无遥测，消息正文在隔离沙箱渲染。预置 18 个邮箱服务的设置条目，其他 IMAP 服务器可手动添加。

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

- 内置 AI 助手：查找待回复邮件、起草回复、整理收件箱，引用来源邮件并在更改前征询
- 本地 MCP 服务器：接入自定义客户端，权限默认关闭且可细化（Trash 权限需确认启用）
- Rust 核心 + 系统 WebView，本地缓存邮件、本地全文搜索，无捆绑浏览器引擎
- 支持自托管 MailX Server 供浏览器使用，含 OIDC 登录与可选远程 MCP

## 适用场景

- 把 Gmail、Outlook、QQ 邮箱等多个邮箱合到一个收件箱阅读
- 让 AI 助手草拟回复并说明依据后再发送
- 希望邮件数据仅存本地、无云中继的隐私优先场景
- 自托管服务器供团队在浏览器中收发邮件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: The local-first, AI-native email client—lightweight, fast, and built to unite all your inboxes effortlessly.
> L36: - **AI native** — The built-in assistant finds what needs a reply across all accounts, drafts responses, and helps 
> L41: - **Local first** — Mail, drafts, and attachments live on your computer, with local full-text search and zero MailX

## 星数曲线

```mermaid
xychart-beta
    title "GuqierMcl/MailX 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 975
    line [29, 47, 72, 85, 106, 114, 124, 177, 205, 218, 243, 279, 291, 302, 308, 314, 425, 523, 577, 598, 618, 629, 653, 739, 809, 841, 889]
```

2026-11-27 29 → 2026-12-26 889（+860）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5cf0a9c86057` · [字段定义](../../DATASET.md)*
