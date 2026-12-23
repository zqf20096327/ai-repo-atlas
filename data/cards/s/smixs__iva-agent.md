# smixs/iva-agent

⭐ 328 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/smixs/iva-agent) · [官网](https://iva-agent.com) · 个人维护

**自托管的 Telegram 个人 AI 助手，带分层记忆与 Obsidian 笔记库**

Iva 以 Telegram bot 形式提供个人 AI 助手服务：用户发送语音、照片、转发的帖子或文字，系统经 Deepgram 转录、视觉模型描述后写入本地 Markdown 笔记库，按日/周/月/年分层汇总并维持一个随每次提示注入的 CORE.md；支持任务提醒、个人 CRM、语义搜索、Google Workspace 操作与 MCP 技能扩展。以一条脚本安装于 Ubuntu/Debian 服务器或 Mac，以两个 systemd 用户服务运行；模型与转写走用户自选的云端 API，自托管边界限于存储与编排。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分层记忆树：逐日逐字日志 + 夜间汇总 + CORE.md 常驻提示
- 语音/视频笔记经 Deepgram nova-3 转录，自动检测 ru/uz/en
- MCP 与单文件技能扩展，支持 userbot 以个人账号收发消息
- 内置提示注入过滤、密钥脱敏与 userbot 反封禁护栏

## 适用场景

- 把日常语音备忘转成任务清单与会议纪要
- 数月后检索与客户的约定和决策记录
- 在聊天里直接操作 Gmail、日历、Drive 并生成文档
- 用 userbot 代读群聊并汇总需要自己处理的消息

## 场景标签

`AI 助手` `知识库管理` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L15: Iva is a self-hosted Telegram AI assistant with layered memory that turns your messages into an Obsidian-compatible
> L53: - **Voice** — voice, audio and video notes transcribed with Deepgram nova-3; auto-detects ru/uz/en.

## 星数曲线

```mermaid
xychart-beta
    title "smixs/iva-agent 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 304 --> 330
    line [306, 309, 312, 314, 315, 317, 318, 319, 320, 321, 322, 324, 326, 327, 328, 328]
```

2026-11-24 306 → 2026-12-23 328（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `39ec73bec99a` · [字段定义](../../DATASET.md)*
