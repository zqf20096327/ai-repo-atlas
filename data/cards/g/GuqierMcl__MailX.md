# GuqierMcl/MailX

⭐ 809 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/GuqierMcl/MailX) · [官网](https://mailxapp.com) · 组织维护 · 中文 README

**本地优先的 AI 邮件客户端：统一多收件箱并由 AI 助手整理回复**

基于 Rust 核心 + 系统WebView（Tauri/React）的桌面邮件客户端，将多个邮箱（预置 Outlook、Gmail、QQ 邮箱等服务的服务器配置，其余 IMAP/SMTP 可手动添加）合并为统一收件箱；邮件、草稿与附件存储在本地，支持本地全文搜索、沙箱渲染与远程图片默认拦截。AI 部分：内置助手跨账户找待回复邮件、起草回复并整理收件箱，可接入本地 MCP 服务器供其他客户端调用；翻译支持内置或自带 DeepL/Microsoft/Google key。提供桌面安装包、Homebrew、源码构建及可自托管的服务器版。限制：归档仅限本地，同步窗口初始 30 天。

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

- 多账户统一收件箱：预置 17 个服务的配置，其他 IMAP/SMTP/POP3 手动添加
- 内置 AI 助手：找待回复邮件、起草回复，解释动作并引用来源邮件
- 本地 MCP 服务器（默认关闭），可连接本地 MCP 客户端操作账户与草稿
- local-first：本地存储与全文搜索，无 MailX 账户、云中继或遥测

## 适用场景

- 把 Gmail、QQ 邮箱、Outlook 等多个邮箱合并到一个客户端阅读
- 让 AI 助手帮我起草回复并整理堆积的收件箱
- 在无遥测、数据留在本机的前提下管理邮件
- 自托管服务器版，在浏览器里使用 MailX

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: The local-first, AI-native email client—lightweight, fast, and built to unite all your inboxes effortlessly.
> L36: - **AI native** — The built-in assistant finds what needs a reply across all accounts, drafts responses, and helps 
> L41: - **Local first** — Mail, drafts, and attachments live on your computer, with local full-text search and zero MailX

## 星数曲线

```mermaid
xychart-beta
    title "GuqierMcl/MailX 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 887
    line [27, 29, 47, 72, 85, 106, 114, 124, 177, 205, 218, 243, 279, 291, 302, 308, 314, 425, 523, 577, 598, 618, 629, 653, 739, 809]
```

2026-11-26 27 → 2026-12-24 809（+782）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7c43e4bafb34` · [字段定义](../../DATASET.md)*
