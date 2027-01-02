# sarvarbekabdupattoyev/dictator-win

⭐ 1,289 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/sarvarbekabdupattoyev/dictator-win) · [官网](https://diktator.uz/) · 个人维护 · 中文 README

**Windows 上的开源 AI agent：控制应用文件 Chrome，经 Telegram 派任务**

面向 Windows 10 1809+/11 的开源 AI agent，可操作桌面应用、文件与 Chrome（UI Automation）、定时任务、连接 Telegram 账号与自建 bot，任务可来自桌面聊天或 Telegram。提供原生与 Docker 隔离两种运行模式，所有模型请求经本地代理转发；可选 Hindsight + PostgreSQL 的 Deep Memory 图谱。安装器下载 Hermes Agent、Python 3.12、uv、Whisper 模型等并校验哈希；提供 Claude Code/Desktop 的 MCP server。安装器尚未代码签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生与 Docker 隔离两种运行模式，容器可关闭网络访问
- 本地 Whisper 语音输入（NVIDIA GPU 用 large-v3-turbo，否则 small）
- Hindsight + PostgreSQL 本地存储的 Deep Memory 图谱
- Telegram 账号/bot 接入及 Allow/Ask/Never 权限规则

## 适用场景

- 让 AI agent 代为操作 Windows 应用、文件和 Chrome 网页
- 出门在外通过 Telegram bot 给家里电脑派任务
- 定时自动执行重复任务并留活动日志
- 本地 Whisper 听写文字

## 场景标签

`GUI 自动化` `语音识别` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: Dictator for Windows, an AI agent for your PC with Telegram and Deep Memory
> L7: Dictator is a free, open-source AI agent for Windows. Ask it to work with desktop apps, Chrome and files, summarize 
> L37: 3. **AI model** — ChatGPT plan, Claude, OpenAI, OpenRouter, Grok, Ollama Cloud, local Ollama (you pick the model),

## 星数曲线

```mermaid
xychart-beta
    title "sarvarbekabdupattoyev/dictator-win 星数(近 22 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 697 --> 1352
    line [751, 758, 755, 819, 821, 826, 827, 829, 828, 829, 1297, 1298, 1297, 1295, 1297, 1295, 1294, 1293, 1291, 1290, 1289, 1289]
```

2026-12-05 751 → 2027-01-02 1,289（+538）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `80dab637d1d4` · [字段定义](../../DATASET.md)*
