# CoWork-OS/CoWork-OS

⭐ 563 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护

**本地优先的开源 AI 代理桌面应用，执行文件/邮件/浏览等实际任务**

面向 macOS 与 Windows 的开源 AI agent 桌面应用，可操作文件与文档、浏览器、收件箱并运行定时机器人，通过 WhatsApp/Telegram/Slack 与其对话。核心机制是时间线展示每一步操作，默认 Ask for approval 配置下工作区内自由执行、越界操作（发送、联网、凭据、导出）需用户批准；访问配置档与硬性限制控制权限。本地优先：工作区、记忆、技能与历史保存在本机，模型经 API key、OpenRouter 登录或本地 Ollama/LM Studio 接入。另提供 cowork CLI 与 Linux headless 服务器。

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

- 时间线逐步展示文件读取、命令与编辑，越界操作需批准
- 本地 Ollama/LM Studio 或 OpenRouter/ChatGPT 登录/API key 多种模型接入，可随时切换
- 记忆为本地 git 文件夹中的 markdown，可读取编辑删除
- 支持导入 Hermes/OpenClaw/Claude Code/Cursor 的配置、技能与 MCP 服务器

## 适用场景

- 让 agent 把一批发票整理成带合计的电子表格并就地修改
- 邮件分类、摘要与回复草稿，发送前由我批准
- 在可见浏览器窗口中做研究并返回带来源的报告
- 部署定时机器人向 Telegram/Slack/Discord 发晨间摘要

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source AI agent desktop app for macOS and Windows that does real work for you: files, doc
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 504 --> 568
    line [516, 509, 539, 544, 546, 547, 549, 550, 551, 553, 554, 555, 557, 559, 561, 562, 563]
```

2026-11-02 516 → 2026-12-05 563（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8cd87ac0f42d` · [字段定义](../../DATASET.md)*
