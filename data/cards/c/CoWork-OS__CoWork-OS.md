# CoWork-OS/CoWork-OS

⭐ 575 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**开源 AI agent 桌面应用：本地优先执行文件/收件箱/浏览器任务**

面向 macOS 与 Windows 的开源 AI agent 桌面应用，为用户执行文件整理、文档生成、浏览器研究、邮件分类与定时机器人等任务。核心机制是时间线可视执行与审批卡：默认 Ask for approval 配置下，工作区内的操作自主运行，发送、网络访问、凭据使用等越界动作停下等待用户确认。通过自带 API key 或 OpenRouter 登录、ChatGPT 登录、本地 Ollama/LM Studio 选择模型；工作区、记忆（本地 git 中的 markdown）、技能与历史保留在本机。支持从 Hermes Agent、OpenClaw、Claude Code、Cursor 导入既有配置，另提供 cowork CLI 与 Linux 无头服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 时间线逐步展示执行过程，审批卡拦截越界动作，访问配置（4 种）与硬限制控制权限
- 记忆以本地 git 文件夹中的纯 markdown 存储，可读、可改、可同步或删除
- 多模型接入：OpenRouter 免 key 免费模型、ChatGPT 登录、Ollama/LM Studio 本地模型、各家 API key
- 支持从 Hermes Agent、OpenClaw、Claude Code、Cursor 导入人设、记忆、技能、MCP 服务器与定时任务

## 适用场景

- 让 agent 把发票文件夹整理成带汇总的电子表格并就地修改
- 分类邮件、起草回复，发送前由我确认
- 让 agent 在可见浏览器窗口做研究并返回带来源的报告
- 给 Telegram/Slack/Discord 挂一个带记忆与日程的机器人

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source AI agent desktop app for macOS and Windows that does real work for you: files, doc
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 16 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 548 --> 576
    line [550, 551, 553, 554, 555, 557, 559, 561, 562, 563, 565, 568, 570, 571, 572, 574]
```

2026-11-15 550 → 2026-12-14 574（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `378ca55df68c` · [字段定义](../../DATASET.md)*
