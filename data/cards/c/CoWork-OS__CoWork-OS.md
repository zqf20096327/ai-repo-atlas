# CoWork-OS/CoWork-OS

⭐ 555 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**本地优先的 AI 代理桌面应用：可见步骤、可审批执行**

开源 AI 代理桌面应用，覆盖文件、文档、浏览器、邮箱与定时任务。关键机制：时间线展示每步操作，访问配置（默认 Ask for approval）在工作区内自由执行、对发送/联网/凭据/导出等操作先请求批准，硬限制即使批准也生效。模型可自带 API key 或经 OpenRouter 登录，也可本地运行 Ollama/LM Studio；工作区、记忆（本地 git 中的 markdown）、技能与历史保留在用户机器上。支持从 Hermes、OpenClaw、Claude Code、Cursor 导入配置。安装器未签名/公证。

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

- 时间线展示每步文件读取、命令与编辑，风险步骤需批准
- 多模型接入：OpenRouter 登录、ChatGPT 登录、API key、本地 Ollama/LM Studio
- 记忆以 markdown 存于本地 git 文件夹，可读取编辑删除
- 可导入 Hermes/OpenClaw/Claude Code/Cursor 的人物、技能、MCP 服务器与机器人配置

## 适用场景

- 把文件夹内容整理成表格、文档等成品文件
- 邮箱分诊、摘要与回复草拟，发送前人工批准
- 定时运行的 Telegram/Slack/Discord 机器人
- 在可见浏览器窗口中做研究并输出带来源的报告

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source AI agent desktop app for macOS and Windows that does real work for you: files, doc
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 17 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-28", "2026-11-29"]
    y-axis "stars" 505 --> 559
    line [512, 514, 515, 517, 516, 509, 539, 544, 546, 547, 549, 550, 551, 553, 554, 555, 555]
```

2026-10-27 512 → 2026-11-29 555（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ef4f79c17527` · [字段定义](../../DATASET.md)*
