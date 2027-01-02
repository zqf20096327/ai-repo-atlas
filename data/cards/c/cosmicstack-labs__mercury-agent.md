# cosmicstack-labs/mercury-agent

⭐ 4,409 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/cosmicstack-labs/mercury-agent) · [官网](https://mercuryagent.sh/) · 组织维护

**运行在本机的个人 AI agent：多渠道接入、权限管控、后台常驻**

以独立二进制或 npm 安装、在本机后台常驻运行的 AI agent，通过桌面端（Tauri）、手机应用、终端及 Telegram/WhatsApp/Discord/Slack/Signal 等渠道访问同一 agent 与记忆。工具覆盖文件、shell、git/GitHub、网页、Gmail/Drive、MCP 与屏幕操作；每次动作经权限系统，含提示注入防御、shell 黑名单与每日 token 预算。本地 Second Brain 以 SQLite 存储，可查看、编辑、清除。MIT 许可，配置与密钥留在本地 ~/.mercury。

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

- 三种权限模式（Auto/Ask Me/Allow All）与提示注入防御
- 15+ 模型提供方接入，含 fallback、prompt caching 与每日 token 预算
- 后台服务常驻，多渠道（桌面/手机/终端/聊天应用）共享同一 agent 与记忆
- Mercury Bots 持久化子 agent，支持定时任务与舰队协作

## 适用场景

- 在本机让 agent 代替我操作文件、shell 和 git 完成编码任务
- 通过 Telegram/WhatsApp 在手机上继续电脑上的任务
- 让带独立预算与权限的 Bot 定时执行研究、写作流水线
- 接入自己的 API 密钥并控制每回复的成本

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11:  Your own AI agent, running on your own computer, reachable from every screen you have.
> L43: |🛠️ **Does the work, not just the talking**|Files, shell, git and GitHub, the web, Gmail/Drive/Docs, MCP servers an
> L47: |💸 **Your models, your budget**|15+ providers (Anthropic, OpenAI, Gemini, DeepSeek, Grok, Bedrock, OpenRouter, Olla

## 星数曲线

```mermaid
xychart-beta
    title "cosmicstack-labs/mercury-agent 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4070 --> 4439
    line [4100, 4103, 4102, 4103, 4104, 4113, 4114, 4118, 4119, 4221, 4291, 4326, 4328, 4332, 4337, 4336, 4339, 4346, 4360, 4365, 4377, 4395, 4400, 4409, 4409]
```

2026-12-04 4,100 → 2027-01-02 4,409（+309）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6a7115125d0c` · [字段定义](../../DATASET.md)*
