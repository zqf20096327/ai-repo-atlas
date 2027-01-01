# memovai/mimiclaw

⭐ 5,881 · C · MIT · 推送 2026-12-31 · [GitHub](https://github.com/memovai/mimiclaw) · [官网](https://mimiclaw.io) · 个人维护 · 中文 README

**把 ESP32-S3 变成经 Telegram 交互的个人 AI 助手固件**

将 ESP32-S3 开发板固件化为个人 AI 助手：通过 Telegram/飞书/WebSocket 接收消息，经 FreeRTOS agent 循环从 flash 选取上下文，调用远程 Anthropic/OpenAI/Gemini 模型并本地执行工具，会话与记忆持久化在板上。支持分层记忆（profile 按查询排序打包进字节预算）、Lua 技能包、受保护多步计划、定时任务与串口 CLI 运行时配置。构建依赖 ESP-IDF v5.5+，硬件需 16 MB flash 与 8 MB PSRAM 的板子。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ESP32-S3 单板运行（约 $5，0.5 W，24/7），无需 Linux/Node.js
- 板上持久记忆：SOUL/USER/MEMORY 等 Markdown 文件与 profile.tsv 结构化记录
- Telegram/飞书/WebSocket 统一进入 FreeRTOS agent 循环，本地分派工具执行
- 串口 CLI 运行时配置与 Lua 技能包、guarded plan 多步调用

## 适用场景

- 用 Telegram 随时给家庭常驻的小设备助手发指令
- 在断网或无服务器环境下保留带记忆的个人 agent
- 给嵌入式设备定制 Lua 技能和定时任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L14: MimiClaw turns a tiny ESP32-S3 board into a personal AI assistant. Plug it into USB power, connect to WiFi, and tal
> L26: Telegram, Feishu and WebSocket messages enter the same FreeRTOS agent loop. The ESP32-S3 selects context from flash
> L47: - An **ESP32-S3 dev board** with 16 MB flash and 8 MB PSRAM (e.g. Xiaozhi AI board, ~$10)

## 星数曲线

```mermaid
xychart-beta
    title "memovai/mimiclaw 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5845 --> 5885
    line [5850, 5851, 5852, 5849, 5850, 5848, 5849, 5852, 5853, 5854, 5858, 5861, 5864, 5865, 5866, 5869, 5871, 5874, 5873, 5876, 5880, 5882, 5881, 5881]
```

2026-12-03 5,850 → 2027-01-01 5,881（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6d852b86d0c3` · [字段定义](../../DATASET.md)*
