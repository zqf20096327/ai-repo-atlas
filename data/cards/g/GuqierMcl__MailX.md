# GuqierMcl/MailX

⭐ 653 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/GuqierMcl/MailX) · [官网](https://mailxapp.com) · 组织维护 · 中文 README

**本地优先的 AI 原生邮件客户端，聚合多邮箱收件箱**

基于 Rust 核心与系统 WebView（Tauri）构建的桌面邮件客户端，支持 Gmail、Outlook、QQ 邮箱等多服务的统一收件箱，任意 IMAP/SMTP 服务器可手动添加。本地缓存邮件与全文搜索，无账号、无遥测；正文在沙箱中渲染、远程图片默认拦截。内置 AI 助手可跨账户找待回复邮件、起草回复并整理收件箱，操作前需确认，可通过本地 MCP 服务器接入其他工具；翻译开箱即用或使用自备 DeepL/Microsoft/Google key。支持桌面三平台安装包、Homebrew、源码构建与自托管 Web 版。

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

- 多邮箱统一收件箱，内置常用服务商配置，支持任意 IMAP/SMTP/POP3 手动添加
- 内置 AI 助手起草回复并整理收件箱，可连接本地 MCP 服务器
- 本地优先：邮件/草稿/附件存本地，无 MailX 账号、云中继或遥测
- 沙箱渲染与远程图片拦截等安全阅读机制

## 适用场景

- 把多个个人/工作邮箱聚合到一个收件箱统一阅读
- 让 AI 助手起草回复并整理积压邮件
- 断网或注重隐私时仍可本地阅读与搜索邮件
- 自托管服务器在浏览器中使用邮件客户端

## 场景标签

 · 领域:桌面应用/邮件通信

## 证据(README 行号)

> L5: The local-first, AI-native email client—lightweight, fast, and built to unite all your inboxes effortlessly.
> L30: - **Fast and light** — Built on a Rust core and the system WebView, with no bundled browser engine. MailX opens str
> L36: - **AI native** — The built-in assistant finds what needs a reply across all accounts, drafts responses, and helps 
> L41: - **Local first** — Mail, drafts, and attachments live on your computer, with local full-text search and zero MailX

## 星数曲线

```mermaid
xychart-beta
    title "GuqierMcl/MailX 星数(近 24 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 715
    line [27, 29, 47, 72, 85, 106, 114, 124, 177, 205, 218, 243, 279, 291, 302, 308, 314, 425, 523, 577, 598, 618, 629, 653]
```

2026-11-26 27 → 2026-12-22 653（+626）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d65f3633cf54` · [字段定义](../../DATASET.md)*
