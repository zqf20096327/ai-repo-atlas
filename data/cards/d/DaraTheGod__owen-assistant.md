# DaraTheGod/owen-assistant

⭐ 4 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/DaraTheGod/owen-assistant) · 个人维护

**Windows 本地语音助手：说话即操作电脑，危险动作先确认**

运行在个人笔记本上的开源语音助手：唤醒词或 Ctrl+Alt+O 触发后，通过 AI agent 规划并调用工具完成打开应用、读写屏幕、点击输入、文件/音乐/天气/搜索等任务。采用三级安全机制（自动/告知/语音确认），固定指令不调用 AI，请求按成本分级路由到不同模型，Control Center 显示花费。需要 OpenRouter 或其他模型 API key，Whisper 本地转写，Windows 10/11，版本 0.1.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三级工具安全等级，发送/删除/支付类动作需语音确认
- 固定指令免 AI 调用，复杂请求分级路由到低成本模型
- 支持自定义模型提供商与本地模型（OpenRouter/DeepSeek/Ollama 等）
- 记忆应用/网站操作经验，多任务并行执行

## 适用场景

- 用语音让电脑代劳打开应用、搜网页、设提醒
- 让 AI agent 执行屏幕操作前先口头确认
- 通过手机网页远程与家中电脑对话

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: Owen is a personal voice assistant that runs on your own laptop. You talk to it, and it uses the computer the way
> L11: How Owen works: you speak, Owen hears you, a shortcut or the AI agent decides, a tool does it after a safety check,
> L15: - **Does whole tasks:** plans, acts, checks its own work, and can run several tasks at the same time.

## 星数曲线

```mermaid
xychart-beta
    title "DaraTheGod/owen-assistant 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-24 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cf67e70779e2` · [字段定义](../../DATASET.md)*
