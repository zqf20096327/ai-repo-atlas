# CoWork-OS/CoWork-OS

⭐ 579 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护

**本地优先的桌面 AI agent 应用：文件/邮件/浏览器/定时任务**

基于 Electron 的开源 AI agent 桌面应用，面向 macOS 与 Windows，可操作文件、文档、浏览器、收件箱与定时机器人。默认 Ask for approval 访问配置：工作区内自主运行，凡涉及发送、网络、凭据或越出工作区的动作先停下来请求批准，时间线展示每一步。自带密钥接入 OpenAI、Anthropic、Gemini、OpenRouter、Groq，或经 Ollama/LM Studio 运行本地模型；工作区、记忆、技能与历史保存在本机，记忆为本地 git 文件夹中的 markdown。可从 Hermes、OpenClaw、Claude Code、Cursor 导入配置。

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

- 每步可见的执行时间线与审批卡，四档访问配置加硬限制
- 多模型接入：API key、OpenRouter 免密登录、本地 Ollama/LM Studio
- 产出可编辑文件：表格、文档、网页、PDF 在对话旁打开
- 记忆为本地 git 中的 markdown，可读改删；支持混合后量子密钥交换与 AES-256

## 适用场景

- 让 agent 把一文件夹发票整理成汇总表格
- 邮件分诊、摘要与起草回复，发送前人工批准
- 定时机器人向 Telegram/Slack/Discord 推送晨报
- 在可观看的浏览器窗口中做带来源的研究报告

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source AI agent desktop app for macOS and Windows that does real work for you: files, doc
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 551 --> 579
    line [553, 554, 555, 557, 559, 561, 562, 563, 565, 568, 570, 571, 572, 574, 575, 577, 577]
```

2026-11-18 553 → 2026-12-17 577（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `de4ce242b23c` · [字段定义](../../DATASET.md)*
