# prompt2app/100mail

⭐ 28 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/prompt2app/100mail) · [官网](https://prompt2app.dev/apps/100mail/) · 组织维护 · 中文 README

**给 Mac/Windows 用户的本地优先开源邮件客户端，带 AI 命令行**

基于 Tauri 2 + Rust + React 的桌面邮箱客户端，通过 IMAP/SMTP 接入 QQ、163/126、腾讯企业邮、Gmail、iCloud、Outlook 等邮箱。功能包括统一收件箱、每 10 秒轮询的快速收信、黑名单与收件规则、稍后提醒、撤回发送、基于 SQLite FTS5 的中文全文搜索。授权码存系统密钥库，邮件数据仅存本机。自带 100mail 命令行（默认关闭），供 Claude Code 等 AI 智能体查看、搜索、发送邮件；Gmail OAuth 需自行配置 Google Client ID。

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

- 统一收件箱支持多账号 IMAP/SMTP，针对 QQ/网易服务器按序号补拉
- 黑名单与收件规则，命中邮件不进收件箱、不弹通知
- 基于 SQLite FTS5 的中文全文搜索与操作符语法
- 自带 100mail CLI（accounts/list/search/send/reply 等）供 AI 智能体读写邮件，默认关闭且按账号授权

## 适用场景

- 把 QQ、163、Gmail 等多个邮箱收进一个桌面收件箱
- 用黑名单和收件规则自动拦截与分流邮件
- 让 Claude Code 等 AI 助手通过命令行查看和发送邮件

## 场景标签

 · 领域:效率/桌面工具（邮件）

## 证据(README 行号)

> L20: 100mail（百邮）是一个开源的桌面邮箱客户端，支持 macOS 和 Windows，用 Tauri 2 + Rust + React 构建，体积小、启动快。支持 QQ 邮箱、163/126、腾讯企业邮、Gmail、iCloud
> L62: |给 AI 用的命令行|自带 100mail 命令，Claude Code 等 AI 助手可以查看、搜索、发送邮件。默认关闭，只能访问你勾选的账号。|`设置`|
> L135: - 自带命令行工具 `100mail`（设置 → AI 智能体 中安装并选择可访问的账号），供 Claude Code、Codex 等 AI 智能体和终端查看、搜索、发送邮件：`accounts`、`list`、`search`

## 星数曲线

```mermaid
xychart-beta
    title "prompt2app/100mail 星数(近 13 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 30
    line [4, 10, 12, 13, 14, 15, 24, 25, 26, 28, 27, 28, 28]
```

2026-12-09 4 → 2027-01-02 28（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `e46571785506` · [字段定义](../../DATASET.md)*
