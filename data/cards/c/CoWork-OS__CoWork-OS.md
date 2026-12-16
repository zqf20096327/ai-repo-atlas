# CoWork-OS/CoWork-OS

⭐ 577 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护

**开源 AI 代理桌面应用：本地优先、每步操作可审批**

面向 macOS 与 Windows 的开源 AI 代理桌面应用，覆盖文件、文档、浏览器、收件箱与定时任务。核心机制是时间线展示每一步操作并按访问配置（Ask for approval 等四档）在敏感动作前请求用户批准，硬性限制即使批准也生效。模型通过自带 API key（OpenAI/Anthropic/Gemini/OpenRouter 等）、ChatGPT 登录或本地 Ollama/LM Studio 接入；工作区、记忆、技能与历史保存在本机，记忆为本地 git 文件夹中的 markdown。提供 CLI（cowork）、多平台机器人（Telegram/Slack/Discord/WhatsApp）与 Hermes/OpenClaw 等配置导入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 时间线可见每步操作，访问配置与硬性限制控制风险动作
- 本地优先：工作区、记忆、历史留在本机，记忆为可编辑 markdown
- 多模型接入：API key、OpenRouter 免 key 模型、本地 Ollama/LM Studio
- 支持 Hermes/OpenClaw/Claude Code/Cursor 配置导入及多渠道定时机器人

## 适用场景

- 让代理批量整理文件并生成可编辑的表格/文档
- 邮件分诊与回复草拟，发送前需人工批准
- 在可见浏览器窗口中做调研并生成带来源的报告
- 给 Telegram/Slack/Discord 部署定时机器人

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source AI agent desktop app for macOS and Windows that does real work for you: files, doc
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce
> L79: npm install -g cowork-os

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 17 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 549 --> 579
    line [551, 553, 554, 555, 557, 559, 561, 562, 563, 565, 568, 570, 571, 572, 574, 575, 577]
```

2026-11-17 551 → 2026-12-16 577（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `7a11686e4e11` · [字段定义](../../DATASET.md)*
