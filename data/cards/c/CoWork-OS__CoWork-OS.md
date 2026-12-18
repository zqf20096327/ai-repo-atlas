# CoWork-OS/CoWork-OS

⭐ 579 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**本地优先的开源 AI 桌面 agent 应用，可视化审批每一步操作**

面向 macOS 与 Windows 的开源 AI agent 桌面应用，代用户完成文件、文档、浏览器、收件箱与定时任务。关键机制：时间线展示每个文件读取、命令与编辑，访问配置档（Ask for approval 等）决定哪些操作需人工批准；本地优先，工作区、记忆（本地 git 中的 markdown）、技能与历史保存在本机；自带 API key 或通过 OpenRouter 登录、本地 Ollama/LM Studio 使用模型；支持从 Hermes/OpenClaw/Claude Code/Cursor 导入配置，另提供 cowork CLI。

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

- 时间线可视化每步操作，访问配置档与硬性限制控制风险动作
- 多模型接入：API key、OpenRouter 登录、本地 Ollama/LM Studio，可按会话切换
- 记忆为本地 git 文件夹中的可编辑 markdown
- 从 Hermes、OpenClaw、Claude Code、Cursor 导入 persona/记忆/技能/MCP/定时任务

## 适用场景

- 让 agent 把一堆发票文件整理成可编辑的电子表格
- 自动分诊收件箱并起草回复，发送前人工批准
- 在可见浏览器窗口中让 agent 做调研并交回带来源的报告
- 部署带独立记忆与定时计划的 Telegram/Slack/Discord 机器人

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L17: CoWork OS is a free, open-source AI agent desktop app for macOS and Windows that does real work for you: files, doc
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce
> L49: |**Any model you choose, switch any time**|OpenRouter sign-in with free models, ChatGPT sign-in, local Ollama or LM

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 551 --> 581
    line [553, 554, 555, 557, 559, 561, 562, 563, 565, 568, 570, 571, 572, 574, 575, 577, 579]
```

2026-11-19 553 → 2026-12-18 579（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e81e003522d8` · [字段定义](../../DATASET.md)*
