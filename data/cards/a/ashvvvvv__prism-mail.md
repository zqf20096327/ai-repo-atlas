# ashvvvvv/prism-mail

⭐ 31 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ashvvvvv/prism-mail) · 个人维护 · 中文 README

**面向个人与小团队的自建邮局，并为 AI Agent 提供邮件读取接口**

PrismMail 是一套自托管邮件管理系统：在部署了 Postfix 与 Dovecot 的 Linux 主机上管理多域名虚拟邮箱，同时通过 IMAP/SMTP 聚合 Gmail、QQ、163/126、iCloud 等第三方信箱。后端 FastAPI + SQLite（WAL 模式），单进程常驻内存约 60 MB，前端提供三套可切换主题。面向 AI Agent 场景提供 `/api/agent/*` REST 接口与 MCP 服务，支持检索邮件、提取 OTP 验证码/验证链接、解析附件与发送回执；生产部署需自配 systemd、反向代理与 Rspamd。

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

- 多域名虚拟邮局：自动生成 MX/SPF/DKIM/DMARC 记录并同步 Postfix/Dovecot 映射
- IMAP/SMTP 聚合第三方信箱（Gmail、QQ、163/126、iCloud 等）
- Agent API 与原生 MCP 服务：验证码/验证链接提取、附件文本解析、邮件收发
- 凭据 Fernet 加密、PBKDF2 口令哈希与 SSRF/DNS Rebinding 防护

## 适用场景

- 为自己的域名搭建并管理多个虚拟邮箱
- 在统一工作台聚合收发 Gmail、QQ 邮箱等外部账户
- 让自动化脚本或 AI Agent 读取验证码、登录链接并发送回执
- 为 MCP 客户端接入邮件检索与发送能力

## 场景标签

 · 领域:邮件系统/AI Agent 基础设施

## 证据(README 行号)

> L19: PrismMail 是一套面向个人与小团队的轻量级邮件管理系统，后端基于 FastAPI 与 SQLite（WAL 模式）构建，单进程常驻内存约 60 MB。
> L23: 2. **程序化邮件读取与验证码提取**：为自动化脚本、MCP 服务及各类 AI Agent 提供结构化 HTTP 接口（`/api/agent/*`），支持按邮箱检索邮件、提取一次性验证码（OTP）或登录验证链接（Magic L
> L61: ### Agent 与自动化接口

## 星数曲线

```mermaid
xychart-beta
    title "ashvvvvv/prism-mail 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 24 --> 32
    line [25, 26, 28, 29, 30, 31, 31]
```

2026-12-10 25 → 2026-12-23 31（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `827d75653e0d` · [字段定义](../../DATASET.md)*
