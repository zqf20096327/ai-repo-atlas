# GuqierMcl/MailX

⭐ 889 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/GuqierMcl/MailX) · [官网](https://mailxapp.com) · 个人维护 · 中文 README

**本地优先、带 AI 助手与 MCP 的多账户邮件客户端**

基于 Rust 内核与系统 WebView（Tauri + React）的桌面邮件客户端，支持多账户统一收件箱、IMAP/SMTP/POP3 收发、本地全文搜索、队列发送与撤回重试、沙箱渲染与远程图片拦截。AI 部分：内置助手跨账户找出待回复邮件、起草回复并整理收件箱，可解释动作、引用来源邮件并在改动前询问；提供本地 MCP 服务器供外部工具接入；翻译支持自带 DeepL/Microsoft/Google 密钥。数据本地存储，无强制账户、云中继或遥测。提供 Windows/macOS/Linux 安装包、Homebrew、源码构建与自托管 Server。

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

- 内置 AI 助手：识别待回复邮件、起草回复、整理收件箱，引用来源邮件并在改动前询问
- 本地 MCP 服务器：外部客户端可读写账户、草稿、附件并直接发送（默认关闭，权限可分项控制）
- 本地优先：邮件/草稿/附件存本地，本地全文搜索，零账户、零遥测，端到端加密配置同步（WebDAV/S3/Gist 等）
- 预配置 19 家邮箱服务（含 Outlook OAuth、Gmail、QQ、163、Feishu 等），任意 IMAP/SMTP 可手动添加

## 适用场景

- 把 Gmail、Outlook、QQ、163 等多个邮箱合并到一个收件箱统一阅读
- 让 AI 助手找出需要回复的邮件并代拟草稿
- 通过本地 MCP 客户端让外部工具安全地管理邮件
- 在无云端依赖的本地环境下检索与阅读邮件

## 场景标签

 · 领域:桌面应用/邮件客户端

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1a80b13cb8f0` · [字段定义](../../DATASET.md)*
