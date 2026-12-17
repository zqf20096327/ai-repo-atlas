# GuqierMcl/MailX

⭐ 523 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/GuqierMcl/MailX) · [官网](https://mailxapp.com) · 个人维护 · 中文 README

**本地优先、内置 AI 助手的跨平台邮件客户端**

基于 Rust 核心与系统 WebView 构建的桌面邮件客户端（Tauri），支持将多个邮箱聚合到统一收件箱，预置 Gmail、iCloud、Outlook、QQ 邮箱等服务的配置条目，其余 IMAP/SMTP 服务器可手动添加。邮件、草稿与附件存储在本地，提供本地全文检索，无账号与遥测。AI 部分：内置助手跨账户识别待回复邮件、起草回复、整理收件箱，可接入本地 MCP 服务器；翻译功能开箱即用或使用用户自备的 DeepL/Microsoft/Google 密钥。已知限制包括本地归档、30 天初始同步窗口等。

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

- 多邮箱统一收件箱，预置 15 类服务配置，支持手动添加 IMAP/SMTP/POP3
- 内置 AI 助手：跨账户识别待回复邮件、起草回复，操作前询问并引用来源邮件
- 本地 MCP 服务器可让本地客户端操作邮件账户与草稿
- 消息体在隔离沙箱中渲染，远程图片默认拦截

## 适用场景

- 把多个邮箱（个人/工作）聚合到一个客户端里统一管理
- 让 AI 助手帮忙起草回复和整理收件箱
- 在本地存储与加密同步的前提下管理邮件数据

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: The local-first, AI-native email client—lightweight, fast, and built to unite all your inboxes effortlessly.
> L29: - **Every account, one inbox** — Add as many mailboxes as you like and read them together. Gmail, iCloud, Outlook, 
> L36: - **AI native** — The built-in assistant finds what needs a reply across all accounts, drafts responses, and helps 

## 星数曲线

```mermaid
xychart-beta
    title "GuqierMcl/MailX 星数(近 19 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 572
    line [27, 29, 47, 72, 85, 106, 114, 124, 177, 205, 218, 243, 279, 291, 302, 308, 314, 425, 523]
```

2026-11-26 27 → 2026-12-17 523（+496）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c5de6d772dd8` · [字段定义](../../DATASET.md)*
