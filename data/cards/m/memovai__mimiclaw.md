# memovai/mimiclaw

⭐ 5,881 · C · MIT · 推送 2026-12-30 · [GitHub](https://github.com/memovai/mimiclaw) · [官网](https://mimiclaw.io) · 个人维护 · 中文 README

**把 ESP32-S3 开发板变成通过 Telegram 对话的个人 AI 助手固件**

用纯 C 编写的固件，将 ESP32-S3 开发板（16 MB flash、8 MB PSRAM）转为常驻的个人 AI 助手：接入 USB 电源与 WiFi 后，经 Telegram/Feishu/WebSocket 收发消息，FreeRTOS agent 循环从 flash 选取上下文、调用远程 Anthropic/OpenAI/Gemini 模型、本地执行工具并返回结果。会话历史与记忆持久化在板上，提供 L3 记忆排序、Lua 技能包、守护式多步计划与串口 CLI 配置。需先安装 ESP-IDF v5.5+ 从源码构建烧录，WiFi/令牌等凭据通过头文件或串口命令配置，WebSocket 与本地页面流量未加密。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- ESP32-S3 单板运行，USB 供电 0.5 W 常驻
- 板上持久化记忆：SOUL/USER/MEMORY 等文件与查询排序的档案记录
- Telegram/Feishu/WebSocket 多通道接入同一 agent 循环
- Lua 技能包与本地离线工具（含 MNIST 演示、传感器规则学习）

## 适用场景

- 用 Telegram 随时给家里的小板发消息安排任务
- 在无 Linux/Node.js 的设备上跑一个常驻个人助理
- 研究资源受限边缘设备上的 agent 与记忆机制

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
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 5843 --> 5885
    line [5846, 5850, 5851, 5852, 5849, 5850, 5848, 5849, 5852, 5853, 5854, 5858, 5861, 5864, 5865, 5866, 5869, 5871, 5874, 5873, 5876, 5880, 5882, 5881]
```

2026-12-02 5,846 → 2026-12-31 5,881（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a681c8623a5d` · [字段定义](../../DATASET.md)*
