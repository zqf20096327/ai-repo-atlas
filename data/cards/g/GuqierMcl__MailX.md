# GuqierMcl/MailX

⭐ 739 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/GuqierMcl/MailX) · [官网](https://mailxapp.com) · 组织维护 · 中文 README

**本地优先的桌面邮件客户端，内置 AI 助手与翻译**

基于 Rust 核心 + Tauri/系统 WebView 的跨平台邮件客户端，支持多账户统一收件箱、IMAP IDLE 推送、草稿与队列发送、本地全文搜索与沙箱渲染。AI 部分：内置助手跨账户寻找待回复邮件、起草回复并整理收件箱，其操作附带说明并引用来源邮件；支持接入自配置模型供应商或本地 Ollama；另提供本地 MCP 服务器供客户端连接。数据全部存于本地，无账户/遥测；同步初始窗口为 30 天、每文件夹每轮最多 1,000 封。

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

- 内置 AI 助手：寻找待回复、起草回复、整理收件箱，引用来源邮件并需确认后操作
- 本地 MCP 服务器（默认关闭）供本地客户端访问账户、草稿与发送
- 翻译开箱即用，或接入 DeepL/Microsoft/Google 自有密钥
- 本地优先：无账户、无云中继、无遥测，支持 WebDAV/S3/Gist 等端到端加密配置同步

## 适用场景

- 把 Gmail、Outlook、QQ 邮箱等多个账户合到一个收件箱阅读
- 让 AI 助手起草回复并整理收件箱
- 在无遥测的本地环境中管理邮件
- 自托管 MailX Server 在浏览器中使用邮件客户端

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L29: - **Every account, one inbox** — Add as many mailboxes as you like and read them together. Gmail, iCloud, Outlook, 
> L36: - **AI native** — The built-in assistant finds what needs a reply across all accounts, drafts responses, and helps 
> L161: |AI assistant & summaries|Your configured model provider (or local Ollama)|Sent only after first-time consent; att

## 星数曲线

```mermaid
xychart-beta
    title "GuqierMcl/MailX 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 810
    line [27, 29, 47, 72, 85, 106, 114, 124, 177, 205, 218, 243, 279, 291, 302, 308, 314, 425, 523, 577, 598, 618, 629, 653, 739]
```

2026-11-26 27 → 2026-12-23 739（+712）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ad704c4f68d2` · [字段定义](../../DATASET.md)*
