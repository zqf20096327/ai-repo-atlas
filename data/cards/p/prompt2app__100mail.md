# prompt2app/100mail

⭐ 28 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/prompt2app/100mail) · [官网](https://prompt2app.dev) · 组织维护 · 中文 README

**开源本地优先的 Mac/Windows 邮件客户端，附带供 AI 智能体调用的命令行**

用 Tauri 2 + Rust + React 构建的桌面邮箱客户端，支持 QQ 邮箱、163/126、腾讯企业邮、Gmail、iCloud、Outlook 等 IMAP/SMTP 账号，提供统一收件箱、约每 10 秒的持续收信、黑名单、收件规则、稍后提醒、定时发送、SQLite FTS5 中文全文搜索等功能，邮件数据仅存本机、授权码存系统密钥库。附带可开启的 CLI（accounts/list/search/send 等），供 Claude Code、Codex 等 AI 智能体读取和发送邮件。通过 Releases 安装包分发，Windows 版为未签名的预览版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一收件箱与持续连接收信，针对 QQ/网易服务器行为按序号补拉
- 黑名单与收件规则：按地址/域名/主题自动处理新邮件
- SQLite FTS5 全文搜索，支持中文与 from:/since: 等语法
- 自带 CLI（search/send/reply 等）供 AI 智能体操作邮件，默认关闭、可按账号授权

## 适用场景

- 把多个 IMAP/SMTP 邮箱合并到一个桌面客户端管理
- 让 Claude Code 等 AI 智能体通过命令行查看、搜索、发送邮件
- 在无云端中转的本地环境下处理日常邮件并做规则过滤

## 场景标签

 · 领域:效率工具/邮件

## 证据(README 行号)

> L7:  开源、本地优先的 Mac / Windows 邮件客户端 · 统一收件箱 · 秒级收信 · 黑名单与收件规则 · 给 AI 用的命令行
> L20: 百邮（100mail）是一个开源的桌面邮箱客户端，支持 macOS 和 Windows，用 Tauri 2 + Rust + React 构建，体积小、启动快。支持 QQ 邮箱、163/126、腾讯企业邮、Gmail、iCloud
> L72: - 自带命令行工具 `100mail`（设置 → AI 智能体 中安装并选择可访问的账号），供 Claude Code、Codex 等 AI 智能体和终端查看、搜索、发送邮件：`accounts`、`list`、`search`、

## 星数曲线

```mermaid
xychart-beta
    title "prompt2app/100mail 星数(近 10 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 30
    line [4, 10, 12, 13, 14, 15, 24, 25, 26, 28]
```

2026-12-09 4 → 2026-12-25 28（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `88c0138fa4ad` · [字段定义](../../DATASET.md)*
