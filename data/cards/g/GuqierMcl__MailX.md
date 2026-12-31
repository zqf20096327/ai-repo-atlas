# GuqierMcl/MailX

⭐ 1,229 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/GuqierMcl/MailX) · [官网](https://mailxapp.com) · 组织维护 · 中文 README

**面向多邮箱用户的本地优先 AI 邮件客户端**

基于 Rust 与系统 WebView 构建的 Tauri 桌面邮件客户端，支持添加多个 IMAP/SMTP/POP3 邮箱统一收件，内置 AI 助手可跨账户找出待回复邮件、起草回复、整理收件箱，并解释其操作和引用来源邮件；另提供本地 MCP 服务器供外部工具接入。邮件、草稿与附件存储在本地，无云中继和遥测；消息正文在隔离沙箱中渲染，远程图片默认阻止。Windows/macOS/Linux 提供安装包，macOS 经签名公证，Windows 与 Linux 构建尚未代码签名。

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

- 内置 AI 助手：找待回复邮件、起草回复、解释操作并引用来源消息
- 本地 MCP 服务器，可将邮件操作接入自己的工具（默认关闭）
- 本地优先：邮件/草稿/附件存本地，全文本地搜索，零账户与遥测
- 内置 Gmail、iCloud、Outlook、QQ 邮箱等 19 种服务的配置条目，支持手动添加任意 IMAP/SMTP

## 适用场景

- 把 Gmail、Outlook、QQ 邮箱等多个账户收进一个收件箱统一阅读
- 让 AI 助手帮我找出需要回复的邮件并起草回复
- 不依赖云服务、在本地管理和搜索全部邮件
- 通过 MCP 让本地客户端代为操作邮件（如归档、草稿）

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: The local-first, AI-native email client—lightweight, fast, and built to unite all your inboxes effortlessly.
> L36: - **AI native** — The built-in assistant finds what needs a reply across all accounts, drafts responses, and helps 
> L30: - **Fast and light** — Built on a Rust core and the system WebView, with no bundled browser engine. MailX opens str

## 星数曲线

```mermaid
xychart-beta
    title "GuqierMcl/MailX 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 1341
    line [106, 114, 124, 177, 205, 218, 243, 279, 291, 302, 308, 314, 425, 523, 577, 598, 618, 629, 653, 739, 809, 841, 889, 906, 952, 1060, 1229]
```

2026-12-02 106 → 2026-12-31 1,229（+1,123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d1800e4ff3ba` · [字段定义](../../DATASET.md)*
