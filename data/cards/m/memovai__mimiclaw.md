# memovai/mimiclaw

⭐ 5,882 · C · MIT · 推送 2026-12-29 · [GitHub](https://github.com/memovai/mimiclaw) · [官网](https://mimiclaw.io) · 个人维护 · 中文 README

**把 ESP32-S3 开发板变成经 Telegram 交互的个人 AI 助手固件**

纯 C 实现的 ESP32-S3 固件，将一块约 5 美元的开发板变为个人 AI 助手：Telegram/飞书/WebSocket 消息进入板端 FreeRTOS agent 循环，从 flash 选择上下文、调用远程 Anthropic/OpenAI/Gemini 模型、本地执行工具并回复。记忆（SOUL.md、MEMORY.md、profile.tsv 等）持久化在板上，支持 cron 定时任务、Lua 技能包、有保护的多步规划，0.5W USB 供电常驻。需先安装 ESP-IDF v5.5+ 并本地编译烧录，硬件要求 16MB flash / 8MB PSRAM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 C 固件，无 Linux/Node.js 依赖，USB 供电 0.5W 可 24/7 运行
- 板载记忆系统：profile 记录按查询排序并打包进字节预算
- agent 本地分发工具：web_search（Tavily/Brave）、cron 任务、Lua 技能
- 串口 CLI 运行时配置，改 WiFi/API key 无需重新编译

## 适用场景

- 在低成本 ESP32-S3 板上常驻一个个人 AI 助手
- 通过 Telegram 随时给家中设备上的助手派任务并让它自主执行定时任务
- 在资源受限边缘设备上实验 agent 记忆选择与工具调用

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: MimiClaw turns a tiny ESP32-S3 board into a personal AI assistant. Plug it into USB power, connect to WiFi, and tal
> L26: Telegram, Feishu and WebSocket messages enter the same FreeRTOS agent loop. The ESP32-S3 selects context from flash

## 星数曲线

```mermaid
xychart-beta
    title "memovai/mimiclaw 星数(近 24 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 5843 --> 5885
    line [5847, 5846, 5850, 5851, 5852, 5849, 5850, 5848, 5849, 5852, 5853, 5854, 5858, 5861, 5864, 5865, 5866, 5869, 5871, 5874, 5873, 5876, 5880, 5882]
```

2026-12-01 5,847 → 2026-12-30 5,882（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `00229ee80f98` · [字段定义](../../DATASET.md)*
