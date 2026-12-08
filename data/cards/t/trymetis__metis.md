# trymetis/metis

⭐ 35 · TypeScript · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/trymetis/metis) · [官网](https://www.trymetis.email) · 组织维护

**自托管邮件/日历/网盘统一客户端，带自定义模型 AI 助手**

开源的邮件、日历与网盘客户端，将 Gmail、Outlook、Zoho、IMAP、CalDAV 等已有账户合并到一个应用中。附加机制包括：可自带模型（OpenAI、Anthropic 或任何 OpenAI 兼容 API，含自托管模型）的 AI 助手，画布式工作流自动化，MCP 接口供 Claude/Cursor 等客户端访问数据，钓鱼警告，远程图片与跟踪器拦截，双因素认证。AGPL 许可，用户可在自己的 Linux 服务器上自托管，也可使用官方托管的 Metis Cloud。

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

- 多账户统一收件箱：Gmail、Outlook、Zoho、IMAP 合并显示
- 自带模型 AI 助手，默认关闭，发送/删除前需用户确认
- MCP 支持：邮件、日历、网盘可被 Claude、Cursor 等客户端调用
- 一条 bootstrap 命令安装，`metis` CLI 管理更新与回滚

## 适用场景

- 把多个邮箱、日历和网盘合并到一个自托管应用
- 用本地或自有 API 的模型在邮箱里做 AI 助手与自动化
- 让 Claude/Cursor 通过 MCP 读写自己的邮件与文件
- 在自有服务器上替代逐一登录多个邮箱服务商

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L18: Metis Suite is an open-source mail, calendar and drive client. It connects to the accounts you already have (Gmail,
> L23: - **AI on your terms.** Bring your own model from OpenAI, Anthropic, or anything with an OpenAI-compatible API, inc
> L54: - **MCP.** Use your mail, calendars and drives from Claude, Cursor, VS Code or any other MCP client, limited to the

## 星数曲线

```mermaid
xychart-beta
    title "trymetis/metis 星数(近 11 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-22", "2026-11-25", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 15 --> 35
    line [16, 17, 18, 19, 20, 21, 22, 23, 24, 34, 34]
```

2026-11-08 16 → 2026-12-08 34（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ae012fb879b4` · [字段定义](../../DATASET.md)*
