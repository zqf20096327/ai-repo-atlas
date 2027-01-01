# manurueda/dardo

⭐ 223 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/manurueda/dardo) · [官网](https://heydardo.com) · 个人维护

**用语音控制 Mac 的开源桌面 agent，复用已有 Claude 套餐**

Rust 编写的 macOS 语音控制 agent：语音经本地 Cohere Transcribe Nano 转写，思考由用户自己的 Claude Code（Claude 套餐）完成，通过屏幕截图与真实点击/键盘操作执行打开应用、查日程、发邮件、多步任务、定时重复等指令；本地语音不出 Mac，仅任务请求计入套餐额度。支持 14 种语言理解、Esc 双击 50ms 内急停、菜单栏面板与 token 用量显示；也可改配 ChatGPT 套餐、本地模型或 API key 后端。仅 macOS 支持全部功能，Windows/Linux 为预览版且只能按键说话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地语音转写（Cohere Transcribe Nano），语音不出 Mac
- 通过用户自有 Claude Code/套餐驱动，无积分制
- 多步任务清单、定时重复执行与 Esc 双击急停
- 支持 14 种语言理解，可用 Ollama/LM Studio/vLLM 等本地后端

## 适用场景

- 全语音操作 Mac：打开应用、翻页、点按钮、输入并发送消息
- 让 agent 执行多步流程，如查车票、加日历、通知联系人
- 定时任务：每 10 分钟检查邮件是否到达并提醒
- 在不额外购买积分的情况下全天使用语音助手

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Dardo is an agent for your computer that you control by talking.
> L191: Claude Code with Sonnet 5.6 does the thinking, and Cohere Transcribe Nano writes down what you say, on your Mac. O
> L223: |🧠 **Thinks**|Claude Sonnet 5.6, through your own Claude Code. It writes the whole way at once, a line for each st

## 星数曲线

```mermaid
xychart-beta
    title "manurueda/dardo 星数(近 8 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 13 --> 242
    line [32, 158, 172, 187, 203, 216, 220, 223]
```

2026-12-24 32 → 2027-01-01 223（+191）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7249e626d831` · [字段定义](../../DATASET.md)*
