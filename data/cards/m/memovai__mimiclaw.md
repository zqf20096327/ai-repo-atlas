# memovai/mimiclaw

⭐ 5,865 · C · MIT · 推送 2026-12-19 · [GitHub](https://github.com/memovai/mimiclaw) · [官网](https://mimiclaw.io) · 个人维护 · 中文 README

**在 $5 ESP32-S3 芯片上运行的个人 AI 助手固件**

MimiClaw 将 ESP32-S3 开发板固件化为一个个人 AI 助手：Telegram/飞书/WebSocket 消息进入 FreeRTOS agent 循环，设备从 flash 选取上下文，调用远程 Anthropic/OpenAI/Gemini 模型，本地执行工具并返回回复。会话历史与记忆持久化在板载 SPIFFS/NVS 上，支持 Lua 技能、cron 任务、心跳任务表与查询排序的记忆选择。需 ESP-IDF v5.5+ 编译烧录，提供 Ubuntu/macOS 构建脚本与串口 CLI 运行时配置。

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

- 纯 C 实现，无 Linux/Node.js，0.5W USB 供电 24/7 运行
- SOUL.md/USER.md/MEMORY.md 等文件构成可编辑人格与长期记忆
- LLM 可通过 cron_add 自行创建持久化定时任务
- 内置 τ-bench、PinchBench 等基准的测量数据章节

## 适用场景

- 用 Telegram 随时给家中常驻的小设备助手发指令
- 断电重启后仍保留记忆与日程的私人助理
- 在无主机环境下定时执行摘要、提醒等自动化任务

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: MimiClaw turns a tiny ESP32-S3 board into a personal AI assistant. Plug it into USB power, connect to WiFi, and tal
> L26: Telegram, Feishu and WebSocket messages enter the same FreeRTOS agent loop. The ESP32-S3 selects context from flash
> L240: The agent dispatches registered tools locally. File tools support paged reads. CSV operators scan data on flash an

## 星数曲线

```mermaid
xychart-beta
    title "memovai/mimiclaw 星数(近 24 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 5836 --> 5867
    line [5838, 5841, 5840, 5844, 5845, 5848, 5846, 5847, 5846, 5850, 5851, 5852, 5849, 5850, 5848, 5849, 5852, 5853, 5854, 5858, 5861, 5864, 5865, 5865]
```

2026-11-22 5,838 → 2026-12-21 5,865（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6708e09816a2` · [字段定义](../../DATASET.md)*
