# onehumanbeing/esp32-iphone-agent

⭐ 6,400 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/onehumanbeing/esp32-iphone-agent) · [官网](https://manina.ai/llm?ref=github) · 个人维护 · 中文 README

**用 $7 ESP32 让 AI 操控真 iPhone/Android 的开源 agent**

以 ESP32-S3 板作眼睛（AirPlay 屏幕镜像接收 H.264）与手（USB/蓝牙 HID 注入点击滑动），iPhone 上的 ESP32 Agent 应用内运行 planner+actor 闭环：指针校准、细点微调、屏幕变化校验、运行录制回放。无需越狱、Mac、Xcode 或开发者账号，支持 iOS 16.4+ 与 Android 6.0+。视觉模型可用内置免费线路、Manina API 或任意 OpenAI 兼容端点；亦提供 Manina CLI、MCP server 及 Locate API（$0.0003/次）。限制：每步需数秒，热点模式消耗蜂窝流量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ESP32-S3 一键网页烧录，手机独立运行任务（无电脑/越狱）
- 内置 planner+actor 闭环：指针校准、变化验证、逐步回放
- 支持 USB 与蓝牙 HID 双模式，可接入任意 OpenAI 兼容视觉模型
- 提供 MCP server、Manina CLI 与付费 Locate API

## 适用场景

- 让 AI 自主完成手机 App 内的任务操作
- 在无 Mac/开发者账号条件下做 iPhone 自动化
- 通过 MCP 在 Claude Code/Cursor 中驱动真机测试
- 用 Midscene 在真 iPhone 上跑自然语言 E2E 测试

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18:  An AI agent that uses a real iPhone like a person.
> L111: - **Closed-loop brain (the app).** Decodes frames in the background (with Dynamic Island status), runs planner + a
> L126: |**Vision model**|Built-in free line, Manina API, or any OpenAI-compatible vision endpoint.|

## 星数曲线

```mermaid
xychart-beta
    title "onehumanbeing/esp32-iphone-agent 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5164 --> 6512
    line [5276, 5340, 5361, 5416, 5458, 5566, 5699, 5796, 5847, 5880, 5898, 5921, 5960, 6054, 6106, 6122, 6136, 6150, 6183, 6200, 6231, 6259, 6283, 6311, 6352, 6380, 6400]
```

2026-11-25 5,276 → 2026-12-24 6,400（+1,124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `308d2acfa00e` · [字段定义](../../DATASET.md)*
