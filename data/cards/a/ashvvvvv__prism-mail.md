# ashvvvvv/prism-mail

⭐ 31 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ashvvvvv/prism-mail) · 个人维护 · 中文 README

**面向个人与小团队的自建多域名邮局，为 AI Agent 提供邮件 API**

PrismMail 是一套自托管邮件管理系统：在部署 Postfix 与 Dovecot 的 Linux 主机上管理多域名虚拟邮箱，同时通过 IMAP/SMTP 聚合 Gmail、QQ、163/126、iCloud 等第三方信箱。它向自动化脚本与 AI Agent 开放 `/api/agent/*` 结构化 HTTP 接口（MCP 场景），支持按邮箱检索邮件、提取一次性验证码与登录验证链接、解析 PDF/文本附件及发信回执。安全侧提供口令 PBKDF2 哈希、外部凭据 Fernet 加密与 SSRF 防护；自建域名收发需自行配置 Postfix 与 Dovecot。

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

- 多域名虚拟邮局编排：自动生成 MX/SPF/DKIM/DMARC 记录并同步 Postfix/Dovecot 映射，失败自动回滚
- 第三方 IMAP/SMTP 聚合，双通道同步策略（增量优先 + 游标回填）
- Agent API：验证码/Magic Link 提取、邮件检索、附件文本抽取、收发回执
- API Key 细粒度策略：只读模式、同步权限控制、邮箱地址白名单

## 适用场景

- 为自动化脚本集中管理自有域名邮箱与第三方信箱
- 让 AI Agent 通过 API 读取注册验证码和登录验证链接
- 个人/小团队在自托管环境替代多客户端切换收发邮件

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: 自建多域名虚拟邮局工作台、第三方 IMAP/SMTP 聚合客户端与自动化 REST 接口服务。
> L22: 1. **自有域名邮局管理与外部信箱聚合**：在已部署 Postfix 与 Dovecot 的 Linux 主机上管理多个自定义域名及虚拟邮箱，同时通过标准 IMAP/SMTP 协议接入 Gmail、QQ 邮箱、网易 163/12
> L23: 2. **程序化邮件读取与验证码提取**：为自动化脚本、MCP 服务及各类 AI Agent 提供结构化 HTTP 接口（`/api/agent/*`），支持按邮箱检索邮件、提取一次性验证码（OTP）或登录验证链接（Magic L

## 星数曲线

```mermaid
xychart-beta
    title "ashvvvvv/prism-mail 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 24 --> 32
    line [25, 26, 28, 29, 30, 31]
```

2026-12-10 25 → 2026-12-19 31（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `28b0b7456dde` · [字段定义](../../DATASET.md)*
