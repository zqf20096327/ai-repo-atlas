# onehumanbeing/esp32-iphone-agent

⭐ 6,122 · Swift · MIT · 推送 2026-12-11 · [GitHub](https://github.com/onehumanbeing/esp32-iphone-agent) · [官网](https://manina.ai/llm?ref=github) · 个人维护 · 中文 README

**用 $7 ESP32 板让视觉模型操控真实 iPhone 的 AI agent**

由三部分组成：ESP32-S3 固件（接收 AirPlay 屏幕镜像并经 USB/蓝牙 HID 注入点击滑动）、iOS/Android App（解码画面、运行 planner+actor 闭环、指针校准与回放记录）、可选 esp32agent MCP server/CLI。无需 Mac、Xcode、开发者账号或越狱，iOS 16.4+ 与 Android 6.0+ 可用。模型侧支持内置免费线路、Manina API 或任意 OpenAI 兼容视觉端点；固件与 iOS App 亦可从源码构建。限制包括镜像 480×1040/5fps、密码与 DRM 画面不可见等。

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

- $7 ESP32-S3 板同时充当眼睛（AirPlay H.264 转发）与手（USB/蓝牙 HID）
- 浏览器一键刷写固件 + TestFlight 安装 App 的四步引导流程
- 自研 Manina-4B 系列 grounding 模型，附 arXiv 论文与 ScreenSpot-v2 成绩
- 提供 esp32agent MCP server 与 CLI，可被 Claude Code/Cursor 等 coding agent 调用

## 适用场景

- 让 AI 代我在真机上完成 App 内重复操作（如语言学习打卡）
- 不越狱、不接 Mac 地做 iPhone UI 自动化
- 用自然语言给 iPhone 写端到端 UI 测试（配合 Midscene）
- 从终端或 coding agent 远程驱动物理手机执行任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16:  An AI agent that uses a real iPhone like a person.
> L17:  A $7 ESP32-S3 board is its eyes (AirPlay) and hands (USB or Bluetooth HID). No jailbreak, no computer, open source
> L56: - **Audio & long runs.** On-device AirPlay audio transcription for listening/voice prompts (how it works), built-in

## 星数曲线

```mermaid
xychart-beta
    title "onehumanbeing/esp32-iphone-agent 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 4767 --> 6227
    line [4888, 4911, 4950, 4990, 5027, 5067, 5106, 5158, 5189, 5227, 5276, 5340, 5361, 5416, 5458, 5566, 5699, 5796, 5847, 5880, 5898, 5921, 5960, 6054, 6106]
```

2026-11-12 4,888 → 2026-12-12 6,106（+1,218）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `81872a325c98` · [字段定义](../../DATASET.md)*
