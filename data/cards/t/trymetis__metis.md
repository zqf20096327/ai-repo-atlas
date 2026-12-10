# trymetis/metis

⭐ 35 · TypeScript · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/trymetis/metis) · [官网](https://www.trymetis.email) · 组织维护

**自托管邮件/日历/网盘客户端，整合多账户并带 BYOM AI 助手**

Metis Suite 是一个开源的邮件、日历与网盘客户端，将 Gmail、Outlook、Zoho、IMAP、CalDAV 等已有账户合并到一个应用中，并叠加 AI 助手、自动化工作流、钓鱼警告与 MCP 接入。默认屏蔽远程图片与跟踪器，密码与令牌加密存储，全员双因素登录。用户可在自己的 Linux 服务器上通过 metis CLI 一条命令自托管（Docker 容器运行），也可使用官方 Metis Cloud 托管实例；许可证为 AGPL-3.0-or-later。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个应用合并多账户：Gmail、Outlook、Zoho、IMAP 邮箱、日历与网盘
- 自带模型（BYOM）：接入 OpenAI、Anthropic 或任何 OpenAI 兼容 API，默认关闭
- 画布式工作流自动化，支持新邮件/日程/网盘变更/定时/webhook 触发与 AI 步骤
- 通过 MCP 从 Claude、Cursor、VS Code 等客户端操作邮件、日历与网盘

## 适用场景

- 把多个邮箱、日历和网盘账户合并到一个自托管收件箱
- 用 AI 助手跨邮箱、日历、文件提问并代办操作（发送/删除前确认）
- 团队或客户分工作区隔离账户、成员与 AI 设置

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L18: Metis Suite is an open-source mail, calendar and drive client. It connects to the accounts you already have (Gmail,
> L23: - **AI on your terms.** Bring your own model from OpenAI, Anthropic, or anything with an OpenAI-compatible API, inc
> L54: - **MCP.** Use your mail, calendars and drives from Claude, Cursor, VS Code or any other MCP client, limited to the

## 星数曲线

```mermaid
xychart-beta
    title "trymetis/metis 星数(近 10 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-22", "2026-11-25", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 17 --> 36
    line [18, 19, 20, 21, 22, 23, 24, 34, 35, 35]
```

2026-11-11 18 → 2026-12-10 35（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `273fcc4b36bf` · [字段定义](../../DATASET.md)*
