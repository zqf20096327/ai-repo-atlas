# memovai/mimiclaw

⭐ 5,864 · C · MIT · 推送 2026-12-18 · [GitHub](https://github.com/memovai/mimiclaw) · [官网](https://mimiclaw.io) · 个人维护 · 中文 README

**把 $5 的 ESP32-S3 开发板固件化为 Telegram 个人 AI 助手**

以纯 C 编写的 ESP32-S3 固件，将开发板变成个人 AI 助手：Telegram、飞书与 WebSocket 消息进入同一 FreeRTOS agent 循环，板端从 flash 选取上下文、调用远端 Anthropic/OpenAI/Gemini 模型、本地执行工具并返回回复。会话历史与记忆（SOUL/MEMORY/HEARTBEAT/cron.json 等文件）持久化在板载 SPIFFS。推理在远端完成，板端不运行模型。需 16MB flash/8MB PSRAM 的板子，通过 ESP-IDF 从源码构建烧录，串口 CLI 支持运行时改配置。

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

- 纯 C 固件运行于 ESP32-S3，无 Linux/Node.js 环境
- Telegram/飞书/WebSocket 统一进入 FreeRTOS agent 循环，远程调用 Anthropic/OpenAI/Gemini
- 板载持久记忆：记忆文件、日程 cron.json、心跳任务列表 HEARTBEAT.md
- 内置 cron 调度与心跳服务，AI 可自主定时触发任务

## 适用场景

- 用 Telegram 随时给一台常驻小设备下任务
- 每日总结、定时提醒、周期性签到等自动化
- 在无 VPS/服务器条件下 24/7 运行个人 agent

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
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 5833 --> 5863
    line [5835, 5836, 5837, 5838, 5841, 5840, 5844, 5845, 5848, 5846, 5847, 5846, 5850, 5851, 5852, 5849, 5850, 5848, 5849, 5852, 5853, 5854, 5858, 5861]
```

2026-11-19 5,835 → 2026-12-18 5,861（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3fad77822eb9` · [字段定义](../../DATASET.md)*
