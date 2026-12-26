# ashvvvvv/prism-mail

⭐ 32 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ashvvvvv/prism-mail) · 个人维护 · 中文 README

**给个人/小团队的自建多域名邮局与 AI Agent 邮件接口**

基于 FastAPI 与 SQLite（WAL 模式）的自托管邮件管理系统：一方面在已部署 Postfix 与 Dovecot 的 Linux 主机上管理多域名虚拟邮箱，自动生成 MX/SPF/DKIM/DMARC 记录；另一方面通过 IMAP/SMTP 聚合 Gmail、QQ、163 等第三方邮箱，在统一工作台收发归类。为自动化脚本与 AI Agent 提供 /api/agent/* REST 接口与原生 MCP 服务器，支持验证码/验证链接提取、附件文本解析与程序化发信。限制：生产自建收发需自行配置 Postfix/Dovecot 与 DNS。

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

- 多域名虚拟邮箱编排，自动生成并同步 DNS 与 Postfix/Dovecot 映射
- 第三方 IMAP/SMTP 聚合，双通道同步策略避免存量邮件阻塞
- Agent API：验证码/Magic Link 提取、附件文本解析、程序化发信
- 原生 MCP 服务器，支持 OAuth 授权客户端接入

## 适用场景

- 自建域名邮箱并集中管理多个第三方信箱
- 让 AI Agent 自动读取注册验证码与登录链接
- 自动化脚本批量收发邮件与解析附件

## 场景标签

 · 领域:邮件/自托管服务

## 证据(README 行号)

> L22: 1. **自有域名邮局管理与外部信箱聚合**：在已部署 Postfix 与 Dovecot 的 Linux 主机上管理多个自定义域名及虚拟邮箱，同时通过标准 IMAP/SMTP 协议接入 Gmail、QQ 邮箱、网易 163/12
> L23: 2. **程序化邮件读取与验证码提取**：为自动化脚本、MCP 服务及各类 AI Agent 提供结构化 HTTP 接口（`/api/agent/*`），支持按邮箱检索邮件、提取一次性验证码（OTP）或登录验证链接（Magic L

## 星数曲线

```mermaid
xychart-beta
    title "ashvvvvv/prism-mail 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-26"]
    y-axis "stars" 24 --> 33
    line [25, 26, 28, 29, 30, 31, 32, 32]
```

2026-12-10 25 → 2026-12-26 32（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `25de5714ed70` · [字段定义](../../DATASET.md)*
