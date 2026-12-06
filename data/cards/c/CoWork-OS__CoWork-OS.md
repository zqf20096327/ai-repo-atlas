# CoWork-OS/CoWork-OS

⭐ 565 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**开源 AI Agent 桌面应用：执行文件、收件箱、浏览器与定时任务**

基于 Electron 的 macOS/Windows 桌面 AI Agent 应用，可操作文件、文档、浏览器、邮箱与定时机器人；每一步在时间线可见，默认 Ask for approval 配置下工作区内自由执行、越界操作（发送/联网/凭据/导出）需人工审批。本地优先，工作区、记忆（本地 git 中的 markdown）、技能与历史保存在本机。接入方式包括 OpenRouter 登录、ChatGPT 登录、API key 或本地 Ollama/LM Studio；提供 npm 安装与 cowork CLI、ACP 接管及从 Hermes/OpenClaw/Claude Code/Cursor 的导入迁移。安装包未经 Apple 公证或 Windows 代码签名。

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

- 时间线逐步可见 + 审批卡（Ask for approval / Approve for me / Full access / Custom 四档访问配置）
- 本地记忆为本地 git 文件夹中的可编辑 markdown
- 支持 Telegram/Slack/Discord/WhatsApp 频道与定时机器人
- 与 Claude/OpenAI/Gemini/OpenRouter/Groq 连接采用混合后量子密钥交换，密钥 AES-256 加密

## 适用场景

- 让 Agent 把一批发票整理成带汇总的电子表格并就地修改
- 邮箱分诊、摘要与起草回复，发送前人工确认
- 可见浏览器窗口中做研究并产出带来源的报告
- 定时机器人向 Telegram/Slack/Discord 发布晨报

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L17: CoWork OS is a free, open-source AI agent desktop app for macOS and Windows that does real work for you: files, doc
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 17 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 504 --> 570
    line [509, 539, 544, 546, 547, 549, 550, 551, 553, 554, 555, 557, 559, 561, 562, 563, 565]
```

2026-11-06 509 → 2026-12-06 565（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ba1611315794` · [字段定义](../../DATASET.md)*
