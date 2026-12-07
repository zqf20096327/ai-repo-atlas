# cosmicstack-labs/mercury-agent

⭐ 4,103 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/cosmicstack-labs/mercury-agent) · [官网](https://mercuryagent.sh/) · 组织维护 · 中文 README

**个人本地常驻 AI agent：代你操作文件/账号并多渠道触达**

运行在用户自己电脑上的常驻 AI agent，通过后台服务提供 24/7 服务，可从 Desktop 应用（Tauri 构建）、iOS/Android 应用、终端 TUI 及 Telegram/WhatsApp/Discord/Slack/Signal 接入同一 agent 与记忆。工具覆盖文件、shell、git/GitHub、网页、Gmail/Drive/Docs 与 MCP server，可生成图像/视频/音乐/语音。安全机制包括三档权限模式、审阅模型自动审批、prompt-injection 防御、shell 黑名单与每日 token 预算。MIT 许可，配置与数据存于 ~/.mercury。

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

- 多渠道接入同一 agent：Desktop、手机（QR 配对）、终端、五个聊天应用
- 三档权限模式与审阅模型自动审批，含 prompt-injection 防御与 shell 黑名单
- 支持 15+ 模型提供商及本地模型（Ollama/LM Studio），带自动回退与每日 token 预算
- Mercury Bots 持久化子 agent 与 Second Brain 本地记忆（SQLite 存储）

## 适用场景

- 让 agent 在自己电脑上执行文件、shell、git 等实际操作任务
- 从手机与电脑接力处理同一任务并保持共享记忆
- 定时运行的自动化研究/写作 bot 流水线
- 通过 Telegram/Discord 等聊天工具远程控制家里电脑上的 agent

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L34: |🖥️ **Everywhere you are**|One agent, one memory, on **Mercury Desktop** (macOS, Windows, Linux), **iPhone and Andr
> L36: |🛡️ **Safe by design**|Every action goes through permissions. **Auto mode** lets a reviewer model approve routine w
> L39: |💸 **Your models, your budget**|15+ providers (Anthropic, OpenAI, Gemini, DeepSeek, Grok, Bedrock, OpenRouter, Olla

## 星数曲线

```mermaid
xychart-beta
    title "cosmicstack-labs/mercury-agent 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3397 --> 4167
    line [3461, 3885, 3891, 3897, 3901, 3902, 3914, 3996, 4027, 4032, 4039, 4045, 4050, 4055, 4060, 4066, 4071, 4075, 4076, 4077, 4079, 4080, 4086, 4100, 4103, 4102, 4103]
```

2026-11-07 3,461 → 2026-12-07 4,103（+642）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `56587a76a9f6` · [字段定义](../../DATASET.md)*
