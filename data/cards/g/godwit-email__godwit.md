# godwit-email/godwit

⭐ 252 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/godwit-email/godwit) · [官网](https://godwit.email) · 个人维护 · 中文 README

**本地脱敏的 AI 邮件桌面客户端，跨 macOS/Windows/Linux**

Go 编写的跨平台桌面邮件客户端，支持任意 IMAP/SMTP 账户，内置 AI 助手 Wit 可读邮件、读附件（PDF/Office/CSV）、总结、翻译并起草回复（只写草稿、不代发）。发送前在本机用本地识别模型对姓名、账号、电话、密钥等做脱敏并记录日志。AI 能力通过统一扩展点开放：SKILL.md 技能、TypeScript 插件（@godwit/sdk）、C ABI 原生插件、MCP 服务器，并对外提供 `godwit mcp` 让其他 agent 读写邮件。安装走 dmg/installer/deb 或脚本；凭据存系统钥匙串，Linux 无钥匙串可用加密文件替代。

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

- 云模型调用前本机脱敏（本地识别模型+脱敏日志），密钥存系统钥匙串
- 接入任意 OpenAI 兼容或 Anthropic 兼容服务，含 Ollama、LM Studio 等本地模型
- 四类扩展：SKILL.md 技能、TypeScript 插件、C ABI 原生插件、MCP 服务器
- `godwit mcp`/MCP over HTTP 让 Claude、Cursor 等外部 agent 读邮件、建草稿

## 适用场景

- 在一个客户端里统一管理 Gmail、Outlook、QQ/163 等多个 IMAP 账户
- 让 AI 总结、翻译邮件并起草回复，同时敏感信息不出本机
- 通过 MCP 把邮箱作为工具接入自己的 agent 工作流
- 用 SKILL.md/插件给邮件客户端添加自定义动作按钮

## 场景标签

`AI 助手` `文档解析` · 领域:对话与助手

## 证据(README 行号)

> L11: Godwit is a desktop email client for macOS, Windows and Linux. It works with any IMAP/SMTP account and ships with a
> L22: - **Wit**: an agent that answers questions about your mail, reads attachments (PDF, Office, CSV) and drafts replies
> L26: - **Your models**: any OpenAI-compatible (Chat Completions or Responses) or Anthropic-compatible service, including

## 星数曲线

```mermaid
xychart-beta
    title "godwit-email/godwit 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 151 --> 261
    line [160, 162, 165, 167, 172, 184, 193, 196, 201, 204, 211, 215, 219, 223, 226, 228, 232, 233, 235, 237, 239, 245, 247, 250, 252]
```

2026-11-26 160 → 2026-12-25 252（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `4e2c329e3854` · [字段定义](../../DATASET.md)*
