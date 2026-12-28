# godwit-email/godwit

⭐ 253 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/godwit-email/godwit) · [官网](https://godwit.email) · 组织维护 · 中文 README

**开源 AI 桌面邮件客户端：本地脱敏后交模型处理邮件**

基于 Go 的跨平台桌面邮件客户端，支持任意 IMAP/SMTP 账户，内置 AI 助手 Wit 可阅读、摘要、翻译邮件并起草回复（只写草稿不发送）。发送前的文本在本机用本地识别模型对姓名、账号、电话、密钥等做脱敏。模型后端可配置为任意 OpenAI 或 Anthropic 兼容服务，含 Ollama、LM Studio 等本地选项，API key 存系统钥匙串。扩展机制包括 SKILL.md 技能、TypeScript 插件、C ABI 原生插件与 MCP 服务器，并提供 godwit mcp 服务端供外部 agent 读写邮件。安装提供 dmg/安装包/deb/Homebrew 与安装脚本。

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

- 发送云端前在本机对敏感信息脱敏，含脱敏日志
- 任意 OpenAI/Anthropic 兼容模型后端，支持 Ollama、LM Studio 本地运行
- SKILL.md/插件/MCP 三类扩展点，内置 AI 功能走同一扩展机制
- godwit mcp 让 Claude Code、Cursor 等 MCP 应用读写邮件与创建草稿

## 适用场景

- 在桌面端统一管理多个 IMAP 邮箱并用 AI 摘要、翻译、起草回复
- 希望在邮件交给云端模型前先本地脱敏保护隐私
- 让 Claude Code 等外部 agent 通过 MCP 读取邮件并生成草稿
- 用 SKILL.md 或插件为邮件客户端添加自定义 AI 动作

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
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 159 --> 261
    line [167, 172, 184, 193, 196, 201, 204, 211, 215, 219, 223, 226, 228, 232, 233, 235, 237, 239, 245, 247, 250, 252, 251, 253, 253]
```

2026-11-29 167 → 2026-12-28 253（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `0c3f30d68a58` · [字段定义](../../DATASET.md)*
