# GuqierMcl/MailX

⭐ 291 · Rust · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/GuqierMcl/MailX) · [官网](https://mailxapp.com) · 个人维护 · 中文 README

**本地优先的跨平台邮件客户端，内置 AI 助手整理收件箱**

基于 Rust 与 Tauri（系统 WebView）构建的桌面邮件客户端，支持多账户统一收件箱、IMAP IDLE 推送、发送队列与撤回、本地全文搜索与沙箱渲染。AI 部分：内置助手跨账户筛选待回复邮件、起草回复并解释操作，翻译支持 DeepL/Microsoft/Google 密钥；用户可配置自己的模型供应商或本地 Ollama，并通过本地 MCP 服务器连接其他工具。邮件数据全部存于本地，无账户、中继或遥测。macOS 构建已签名公证，Windows/Linux 构建未签名。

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

- 多账户统一收件箱，内置 13 种邮箱服务的自动配置（OAuth 与授权码）
- 内置 AI 助手筛选待回复邮件、起草回复、整理收件箱，操作前询问
- 本地 MCP 服务器可连接其他本地客户端操作邮件与草稿
- 本地优先：邮件/草稿/附件存于本机，无账户与遥测

## 适用场景

- 把 Gmail、QQ 邮箱等多个账户合并到一个收件箱阅读
- 让 AI 助手帮我起草回复并整理收件箱
- 在无云服务的本地环境下安全管理邮件与附件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: The local-first, AI-native email client—lightweight, fast, and built to unite all your inboxes effortlessly.
> L30: - **AI native** — The built-in assistant finds what needs a reply across all accounts, drafts responses, and helps 
> L35: - **Local first** — Mail, drafts, and attachments live on your computer, with local full-text search and zero MailX

## 星数曲线

```mermaid
xychart-beta
    title "GuqierMcl/MailX 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1 --> 317
    line [27, 29, 47, 72, 85, 106, 114, 124, 177, 205, 218, 243, 279, 291]
```

2026-11-26 27 → 2026-12-12 291（+264）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `af39efeddf3a` · [字段定义](../../DATASET.md)*
