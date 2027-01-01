# jubayer27/Asistoo

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/jubayer27/Asistoo) · 个人维护

**Mac 本地语音助手：语音管理邮件日历任务**

运行在用户自己电脑上的语音个人助手，覆盖邮件读写、日历安排、任务提醒、新闻摘要、语音控制 Mac 界面与记账；语音识别与 AI 均在本机运行（Ollama、whisper.cpp），数据本地加密存储。固定规则处理常见命令以减少等待，敏感操作需确认后执行。提供 release 安装包，Mac Apple 芯片为主用平台，Windows/Linux 为实验性；可选接入自持 key 的云端 AI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音、AI 与数据全部本地运行，本地加密存储，无订阅无账号
- 可选接入 NVIDIA/Groq/Cerebras/OpenRouter 云端 AI（用户自备 key）
- 固定规则直接处理常见命令，无需等待 AI
- 应用内下载语音模型（自 60 MB 起）

## 适用场景

- 用语音读邮件、回复邮件并确认发送
- 口述日程与提醒并存入日历
- 语音操作 Mac 上的其他应用

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **A voice assistant that runs on your own computer.**
> L4: Your email, calendar, tasks, news and Mac, by voice, with a local AI. No subscription and no Asistoo account.
> L31: - **Private by design.** Speech, voice and AI run on your computer, and your data is stored encrypted there.
> L56: 1. **Local AI (optional):** Ollama, which is free. The guide picks a model that fits your memory, 1 to 7 GB. 16 GB 

## 星数曲线

```mermaid
xychart-beta
    title "jubayer27/Asistoo 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0dd7fe99add4` · [字段定义](../../DATASET.md)*
