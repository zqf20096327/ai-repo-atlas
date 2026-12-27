# CoWork-OS/CoWork-OS

⭐ 588 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**本地运行的桌面 AI 代理应用：代替 Claude Cowork 执行文件/邮件/浏览器任务**

面向 macOS 和 Windows 的开源桌面 AI 代理应用，在用户本机运行任务：处理文件与表格、管理收件箱草稿、可观察的浏览器操作、定时机器人（Telegram/Slack/Discord/WhatsApp）、终端命令执行等。每步操作在时间线可见，默认审批配置下离开工作区的动作（发送、联网、凭据）先询问。模型通过 API key（OpenAI、Anthropic、Gemini、OpenRouter 等）或本地 Ollama/LM Studio 接入，工作区、记忆与历史保留在本机。安装支持 macOS/Windows 安装脚本与 npm，Linux 提供无头服务器包。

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

- 工作区内的动作自动执行，离开工作区的动作弹出审批卡等待确认
- 记忆为本地 git 文件夹中的可编辑 markdown，可链接 Obsidian/Git/Notion 笔记
- 支持从 Hermes Agent、OpenClaw、Claude Code、Cursor 导入配置（人格、记忆、技能、MCP 服务器）
- 任意模型可切换：OpenRouter 登录、ChatGPT 登录、本地 Ollama/LM Studio 或 API key

## 适用场景

- 把文件夹里的发票整理成带汇总的电子表格
- 让代理分拣邮件、总结并起草回复，由我确认后发送
- 给 Telegram/Slack/Discord 挂一个定时汇报的机器人
- 在可观看可接管的浏览器窗口里让代理做调研并输出带来源的报告

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source alternative to Claude Cowork: an AI agent desktop app for macOS and Windows that d
> L46: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce
> L104: 4. **Watch and approve.** The timeline shows each step. Work inside the workspace runs on its own; anything that s

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 22 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 552 --> 591
    line [555, 557, 559, 561, 562, 563, 565, 568, 570, 571, 572, 574, 575, 577, 579, 580, 581, 584, 585, 586, 587, 588]
```

2026-11-28 555 → 2026-12-27 588（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4bb7c0ea348c` · [字段定义](../../DATASET.md)*
