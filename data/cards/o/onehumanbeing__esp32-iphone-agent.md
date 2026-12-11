# onehumanbeing/esp32-iphone-agent

⭐ 6,054 · Swift · MIT · 推送 2026-12-09 · [GitHub](https://github.com/onehumanbeing/esp32-iphone-agent) · [官网](https://manina.ai/llm?ref=github) · 个人维护 · 中文 README

**让 AI 通过 $7 ESP32 板操控真实 iPhone/Android 执行任务**

开源 AI agent 项目：用 ESP32-S3 板充当 iPhone 的"眼睛"（AirPlay 屏幕镜像）与"手"（USB/蓝牙 HID 模拟触控），配合内建免费模型线、Manina API 或任意 OpenAI 兼容视觉模型，在手机上闭环运行 planner+actor 模型完成点击、滑动等操作，无需 Mac、Xcode、开发者账号或越狱。支持 iPhone 8 起（iOS 16.4+）与 Android 6.0+，提供 TestFlight 安装的 iOS 应用、Android 应用、Web 一键烧录固件、MCP server 与 CLI（esp32agent/manina），并发布自研 Manina-4B 视觉定位模型（ScreenSpot-v2 mobile 96.81%）。限制包括镜像分辨率 480×1040、最高 5 fps、每步需数秒。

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

- $7 ESP32-S3 板经 AirPlay 取屏、USB/蓝牙 HID 注入操作，无需 Mac/越狱
- 内建免费 AI 线，或接入任意 OpenAI 兼容视觉 API（含本地 vLLM/llama.cpp/Ollama）
- 提供 MCP server 与 CLI，可从 Claude Code、Cursor 等 coding agent 驱动真机
- 发布自研 Manina-4B-HD 开源权重定位模型，ScreenSpot-v2 mobile 96.81%

## 适用场景

- 让 AI 在真实手机上自动完成 App 内操作（如刷课、设置）
- 通过 MCP 让 Claude Code/Cursor 操控 iPhone 做端到端测试
- 在无 Mac、不越狱的条件下实现 iOS 自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16:  An AI agent that uses a real iPhone like a person.
> L85: - **Closed-loop brain (the app).** Decodes frames in the background (with Dynamic Island status), runs planner + ac
> L100: |**Vision model**|Built-in free line, Manina API, or any OpenAI-compatible vision endpoint.|

## 星数曲线

```mermaid
xychart-beta
    title "onehumanbeing/esp32-iphone-agent 星数(近 26 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 4730 --> 6174
    line [4850, 4888, 4911, 4950, 4990, 5027, 5067, 5106, 5158, 5189, 5227, 5276, 5340, 5361, 5416, 5458, 5566, 5699, 5796, 5847, 5880, 5898, 5921, 5960, 6054, 6054]
```

2026-11-11 4,850 → 2026-12-11 6,054（+1,204）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `b507950142c9` · [字段定义](../../DATASET.md)*
