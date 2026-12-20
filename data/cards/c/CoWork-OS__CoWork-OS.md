# CoWork-OS/CoWork-OS

⭐ 580 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**本地运行的桌面 AI agent 应用：操作文件、收件箱与浏览器做实际工作**

面向 macOS 与 Windows 的开源桌面 AI agent 应用，在用户自己的机器上执行任务：整理文件并生成电子表格、文档、网页与 PDF，分拣邮件并起草回复，在可见浏览器窗口中检索并输出带来源的报告，运行带独立记忆与定时的机器人，接入 Telegram/Slack/Discord/WhatsApp。每个步骤在时间线可见，默认 Ask for approval 档案下工作区内自主运行，越界动作（发送、联网、凭据、导出）需用户批准。通过 API key、OpenRouter 登录或本地 Ollama/LM Studio 选择模型。提供安装脚本与 npm 全局安装，Linux 有无头服务器包。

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

- 桌面应用内生成并就地编辑电子表格、文档、deck、网页与 PDF
- 时间线显示每步操作，访问档案控制哪些动作等待批准
- 支持 OpenRouter 登录、ChatGPT 登录、API key 与本地 Ollama/LM Studio 模型切换
- 可从 Hermes、OpenClaw、Claude Code、Cursor 导入配置

## 适用场景

- 把文件夹里的发票整理成带汇总的电子表格
- 让 agent 分拣邮件、起草回复，发送前由我批准
- 定时让机器人向 Telegram 或 Slack 发送晨间摘要
- 完全用本地模型运行，数据不出本机

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source alternative to Claude Cowork: an AI agent desktop app for macOS and Windows that d
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 18 点)"
    x-axis ["2026-11-21", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 552 --> 582
    line [554, 555, 557, 559, 561, 562, 563, 565, 568, 570, 571, 572, 574, 575, 577, 579, 580, 580]
```

2026-11-21 554 → 2026-12-20 580（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f1ee3733e894` · [字段定义](../../DATASET.md)*
