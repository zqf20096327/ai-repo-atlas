# webkubor/wicket

⭐ 13 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/webkubor/wicket) · [官网](https://wicket.webkubor.online/) · 个人维护 · 中文 README

**人和 AI Agent 共用的 Mac 邮箱客户端，Agent 经 MCP 受控读写**

基于 Tauri 的 macOS 邮件客户端：将多个 Gmail、163、126、QQ 邮箱聚合到一个收件箱，从邮件中提取验证码一键复制，内置 TOTP 两步验证身份验证器，IMAP 直连邮箱服务器，密码存 macOS 钥匙串。Agent 集成机制：Claude Code、Codex、Cursor 等经 MCP 申请读写权限，用户在审批框中限定账号、发件人范围和时长，Agent 只能写草稿、发信需用户确认，全部操作写入审计日志。另提供零第三方依赖的 wicket 命令行，支持 --json 输出供脚本和 Agent 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 经 MCP 申请权限，审批框限定账号/发件人/主题与时长，可随时撤销
- Agent 只能写草稿，发送需用户点击确认，操作全程写审计日志
- 多邮箱聚合收件箱与验证码一键复制，内置 TOTP 身份验证器
- 自带 wicket 命令行（仅 Python 标准库），--json 输出供脚本调用

## 适用场景

- 让 Claude Code 等 Agent 帮忙找验证码、起草回信，而不交出邮箱密码
- 在 macOS 上一个窗口管理 Gmail 和 163 等多个邮箱
- 集中获取邮件验证码与 TOTP 动态码
- 用命令行脚本化读取邮件和提取验证码

## 场景标签

 · 领域:效率工具/邮件客户端

## 证据(README 行号)

> L5: **人和 AI Agent 都能用的 Mac 邮箱。你在 App 里收所有邮箱的信、一键拿验证码；Claude Code、Codex 经 MCP 读信、写草稿，每次都要你批准。开源免费。**
> L45:  所有邮箱，一个收件箱 多个 Gmail、163、126、QQ 放进一个窗口。「全部收件箱」一次看完，搜索一次搜遍。IMAP 直连邮箱服务器，邮件不经过任何第三方。
> L48:  AI Agent 走小门 Claude Code、Codex、Cursor 等 Agent 经 MCP 读写邮件，必须先申请、你批准；只能写草稿，发信要你点；每一步写进审计日志。Wicket 能找到本机装了哪些 Agent，一键

## 星数曲线

```mermaid
xychart-beta
    title "webkubor/wicket 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 14
    line [3, 4, 13, 13]
```

2026-12-10 3 → 2027-01-02 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `3b0cf9f3bee1` · [字段定义](../../DATASET.md)*
