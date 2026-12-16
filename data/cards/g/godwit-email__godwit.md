# godwit-email/godwit

⭐ 233 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/godwit-email/godwit) · [官网](https://godwit.email) · 组织维护 · 中文 README

**跨平台桌面邮件客户端，内置 AI 助手并以本地脱敏保护隐私**

以 Go 编写的桌面邮件客户端，支持 macOS/Windows/Linux，接入任意 IMAP/SMTP 账户并提供邮件同步、会话视图、标签规则、搜索与退订等功能。内置助手 Wit 可阅读附件、回答邮件问题、总结、翻译与撰写草稿（只写不发）。发送给云端模型前在本机用本地识别模型对姓名、号码、密钥等做脱敏；所有 AI 能力通过 Skills（SKILL.md）、TypeScript 插件、原生插件与 MCP 服务器等扩展点开放，也向 Claude Code、Cursor 等 MCP 应用提供 `godwit mcp` 接口。安装方式为官网安装包、Homebrew、微软商店或 Linux 脚本。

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

- 发送云端模型前在本机对敏感信息做脱敏并记录掩码日志
- 支持任意 OpenAI/Anthropic 兼容模型服务，含 Ollama 与 LM Studio 本地运行时
- Skills/插件/MCP 服务器三层扩展机制，AI 功能与应用共享同一扩展点
- `godwit mcp` 让外部 MCP 应用读取邮件与创建草稿

## 适用场景

- 在桌面端集中管理多个 IMAP/SMTP 邮箱并离线同步
- 让 AI 总结、翻译邮件并起草回复，由本人确认后发送
- 连接本地模型运行时以减少邮件内容外发
- 为 Wit 编写 SKILL.md 技能或 TypeScript 插件扩展功能

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: Godwit is a desktop email client for macOS, Windows and Linux. It works with any IMAP/SMTP account and ships with a
> L22: - **Wit**: an agent that answers questions about your mail, reads attachments (PDF, Office, CSV) and drafts replies
> L26: - **Your models**: any OpenAI-compatible (Chat Completions or Responses) or Anthropic-compatible service, including

## 星数曲线

```mermaid
xychart-beta
    title "godwit-email/godwit 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 130 --> 241
    line [139, 140, 142, 146, 147, 149, 150, 153, 160, 162, 165, 167, 172, 184, 193, 196, 201, 204, 211, 215, 219, 223, 226, 228, 232]
```

2026-11-17 139 → 2026-12-16 232（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `7b2b9330b480` · [字段定义](../../DATASET.md)*
