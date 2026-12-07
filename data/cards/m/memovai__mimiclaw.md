# memovai/mimiclaw

⭐ 5,850 · C · MIT · 推送 2026-12-04 · [GitHub](https://github.com/memovai/mimiclaw) · [官网](https://mimiclaw.io) · 个人维护 · 中文 README

**把 ESP32-S3 五美元芯片变成 Telegram 个人 AI 助手的固件**

MimiClaw 是运行在 ESP32-S3 上的纯 C 固件，将开发板变成个人 AI 助手：接入电源与 WiFi 后，通过 Telegram、飞书或 WebSocket 与其对话，设备从 flash 选取上下文，调用远程 Anthropic/OpenAI/Gemini 模型并执行本地工具。会话历史与长期记忆（SOUL.md/MEMORY.md 等）持久化在板载 flash，重启后保留。内置 cron 调度器、heartbeat 主动任务检查、ReAct 工具循环与 Lua 技能包。需 ESP-IDF v5.5+ 编译烧录，硬件要求 16 MB flash 与 8 MB PSRAM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 C 实现运行于 ESP32-S3，FreeRTOS agent 循环，0.5 W USB 供电
- 板载持久化记忆系统：人格、用户画像、长期记忆与聊天历史
- AI 可自建 cron 定时任务并经 heartbeat 周期性自主执行
- 本地工具分发：网页搜索、分页读文件、CSV 流式算子、Lua 技能

## 适用场景

- 用 Telegram 随时给随身 AI 助手派发任务
- 低成本 24/7 常驻设备上跑个人 agent 与定时提醒
- 在资源受限边缘设备上实验记忆选取与工具调用策略

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: MimiClaw turns a tiny ESP32-S3 board into a personal AI assistant. Plug it into USB power, connect to WiFi, and tal
> L26: Telegram, Feishu and WebSocket messages enter the same FreeRTOS agent loop. The ESP32-S3 selects context from flash
> L226: The agent dispatches registered tools locally. File tools support paged reads. CSV operators scan data on flash an

## 星数曲线

```mermaid
xychart-beta
    title "memovai/mimiclaw 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 5799 --> 5856
    line [5803, 5822, 5824, 5822, 5823, 5826, 5828, 5830, 5834, 5835, 5836, 5837, 5838, 5841, 5840, 5844, 5845, 5848, 5846, 5847, 5846, 5850, 5851, 5852, 5849, 5850]
```

2026-11-07 5,803 → 2026-12-07 5,850（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `26dff64330fa` · [字段定义](../../DATASET.md)*
