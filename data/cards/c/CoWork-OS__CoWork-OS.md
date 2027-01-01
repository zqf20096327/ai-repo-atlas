# CoWork-OS/CoWork-OS

⭐ 596 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护

**本机运行的桌面 AI agent，替代 Claude Cowork 处理文件/邮件/浏览器任务**

Electron 桌面应用（macOS/Windows/Linux），在用户本机运行 AI agent，操作文件、文档、浏览器、收件箱与定时任务；通过审批卡与访问档案控制越界动作（发送、联网、凭证）。模型可自带 API key（OpenAI、Anthropic、Gemini、OpenRouter、Groq）或经 Ollama/LM Studio 本地运行；可经 WhatsApp/Telegram/Slack/Discord 消息交互；记忆为本地 git 中的 markdown；另提供 cowork CLI、无头服务器与 Docker 自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工作区内自由执行、越界动作先弹审批卡，4 种访问档案+硬限制
- 多模型接入：OpenRouter 免 key 登录、ChatGPT 登录、Ollama/LM Studio 本地、各厂商 API key
- 生成可编辑文件（表格/文档/网页/PDF）并自检保存结果，附时间线逐步可见
- 记忆为本地 git 中的 markdown，可编辑；支持从 Hermes/OpenClaw/Claude Code/Cursor 导入配置

## 适用场景

- 让 agent 把一批发票文件夹整理成带汇总的表格
- 自然语言代管收件箱：分拣、摘要、起草回复由我确认后发送
- 在可见浏览器窗口里做调研并回收带来源的报告
- 给 Telegram/Slack 挂定时 bot 做晨报

## 场景标签

`AI 助手` `浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source alternative to Claude Cowork: an AI agent desktop app for macOS and Windows that d
> L56: |**Any model you choose, switch any time**|OpenRouter sign-in with free models, ChatGPT sign-in, local Ollama or LM

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 558 --> 599
    line [561, 562, 563, 565, 568, 570, 571, 572, 574, 575, 577, 579, 580, 581, 584, 585, 586, 587, 588, 591, 592, 594, 596]
```

2026-12-03 561 → 2027-01-01 596（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `58686fdaea10` · [字段定义](../../DATASET.md)*
