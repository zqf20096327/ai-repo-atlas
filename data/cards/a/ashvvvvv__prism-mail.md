# ashvvvvv/prism-mail

⭐ 31 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ashvvvvv/prism-mail) · 个人维护 · 中文 README

**给个人/小团队的自建多域名邮局与 AI Agent 邮件接口**

PrismMail 是一套面向个人与小团队的轻量级邮件管理系统，后端 FastAPI + SQLite（WAL），前端 Vue 3，内置三套可切换主题的 Web 界面。两条主线：一是在装有 Postfix/Dovecot 的 Linux 主机上管理多个自有域名与虚拟邮箱，并通过 IMAP/SMTP 聚合 Gmail、QQ、163/126、iCloud 等第三方账户集中收发；二是提供 `/api/agent/*` 结构化 REST 接口与原生 MCP 服务，供自动化脚本与 AI Agent 检索邮件、提取验证码/登录链接、读取附件并发信，支持只读 API Key 与白名单控制。自建域名收发需自行配置 Postfix/Dovecot。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多域名虚拟邮局管理，自动生成 MX/SPF/DKIM/DMARC 解析记录
- IMAP/SMTP 聚合第三方邮箱，双通道增量同步策略
- Agent API 与 MCP 服务：验证码/验证链接提取、附件文本解析、程序化发信
- 凭据 Fernet 加密、SSRF 防护与只读 Key 等安全机制

## 适用场景

- 自有域名自建邮局并集中管理多个外部邮箱
- 让 AI Agent 自动读取邮件并提取验证码/登录链接
- 自动化脚本程序化收发与解析邮件附件

## 场景标签

 · 领域:邮件/自托管基础设施

## 证据(README 行号)

> L19: PrismMail 是一套面向个人与小团队的轻量级邮件管理系统，后端基于 FastAPI 与 SQLite（WAL 模式）构建，单进程常驻内存约 60 MB。
> L22: 1. **自有域名邮局管理与外部信箱聚合**：在已部署 Postfix 与 Dovecot 的 Linux 主机上管理多个自定义域名及虚拟邮箱，同时通过标准 IMAP/SMTP 协议接入 Gmail、QQ 邮箱、网易 163/12
> L23: 2. **程序化邮件读取与验证码提取**：为自动化脚本、MCP 服务及各类 AI Agent 提供结构化 HTTP 接口（`/api/agent/*`），支持按邮箱检索邮件、提取一次性验证码（OTP）或登录验证链接（Magic L

## 星数曲线

```mermaid
xychart-beta
    title "ashvvvvv/prism-mail 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 24 --> 32
    line [25, 26, 28, 29, 30, 31, 31]
```

2026-12-10 25 → 2026-12-21 31（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b5b6eba8bc7e` · [字段定义](../../DATASET.md)*
