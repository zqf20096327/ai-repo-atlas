# CoWork-OS/CoWork-OS

⭐ 572 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护

**本地优先的开源 AI 代理桌面应用：文件/收件箱/浏览器自动化**

基于 Electron 的 macOS/Windows 桌面应用，用户以自然语言下达任务，代理在本地工作区内读写文件、生成文档/表格/PDF、操作可见浏览器、整理邮件收件箱并运行定时机器人。默认 Ask for approval 配置下，发送、联网、使用凭据等离开工作区的动作需用户在审批卡上确认，时间线逐条展示每步操作。模型通过 API key、OpenRouter 登录、ChatGPT 登录或本地 Ollama/LM Studio 接入，工作区、记忆（本地 git 中的 markdown）与历史保留在本机；提供 cowork CLI 与 Linux 无头服务器，支持从 Hermes/OpenClaw/Claude Code/Cursor 导入配置。安装包未经 Apple 公证或 Windows 代码签名。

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

- 时间线逐步展示文件读取、命令与编辑，风险动作出审批卡，硬限制在批准后仍生效
- 支持多模型接入：OpenRouter 免费模型、ChatGPT 登录、本地 Ollama/LM Studio、各厂商 API key，可按对话切换
- 记忆为本地 git 文件夹中的纯 markdown，可读改同步删除
- 与 Claude/OpenAI/Gemini/OpenRouter/Groq 的连接使用混合后量子密钥交换，密钥以 AES-256 加密存储

## 适用场景

- 把一批发票文件整理成带供应商汇总的表格并就地修改
- 邮件分诊、摘要与起草回复，发送前逐条批准
- 让代理在可见浏览器中调研并返回带来源的报告
- 部署带独立记忆与日程的 Telegram/Slack/Discord 机器人做定时汇报

## 场景标签

`浏览器自动化` `AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source AI agent desktop app for macOS and Windows that does real work for you: files, doc
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 16 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 547 --> 574
    line [549, 550, 551, 553, 554, 555, 557, 559, 561, 562, 563, 565, 568, 570, 571, 572]
```

2026-11-14 549 → 2026-12-13 572（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `f41ac3408487` · [字段定义](../../DATASET.md)*
