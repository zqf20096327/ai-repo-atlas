# MrVempiree/Aureluis-Ai

⭐ 3 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/MrVempiree/Aureluis-Ai) · 个人维护

**自托管 Telegram AI 机器人：多提供商回退的编程与防御安全助手**

自托管的 Telegram 机器人，将聊天接入 Gemini、Groq、OpenRouter 三个 AI 提供商并按序自动回退。面向软件开发、安全编码与防御安全工作：代码审查、漏洞解释、检测规则编写、CTF 解题与可疑样本分诊；AI 回复中的代码块被自动提取为可下载文件（40+ 语言）。带管理员控制（封禁/广播/日志）、会话持久化（JSON 文件、2 小时过期）与 80 个自动化测试。无 SaaS，需自备 bot token、API key 与服务器；二进制文件不做内容分析。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemini→Groq→OpenRouter 失败或限流时自动回退
- 代码块自动提取为 Telegram 文件下载（40+ 语言）+ JSON 打包
- 防御安全命令集：/analyze /ctf /scan /obfuscate 等，高危命令限 owner
- 会话按用户持久化，40 条历史、1000 会话上限

## 适用场景

- 在 Telegram 中获得带文件下载的代码生成助手
- CTF 解题与授权安全测试的辅助分析
- 自托管场景下按可用性自动切换多家 AI 提供商
- 团队机器人的用户管理与对话日志审计

## 场景标签

`聊天机器人` `代码生成` `代码审查` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L28: **Aureluis-Ai** is a self-hosted Telegram bot that turns any Telegram chat into a multi-provider AI assistant. You 
> L55: - **Multi-provider fallback** — Gemini → Groq → OpenRouter, automatically, on failure or rate limit.
> L30: It is built for software development, secure coding, and defensive security work: reviewing code, explaining vulner

## 星数曲线

```mermaid
xychart-beta
    title "MrVempiree/Aureluis-Ai 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `fbb8fcf12571` · [字段定义](../../DATASET.md)*
