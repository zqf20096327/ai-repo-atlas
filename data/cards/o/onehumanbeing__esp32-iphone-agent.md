# onehumanbeing/esp32-iphone-agent

⭐ 5,847 · Swift · MIT · 推送 2026-12-03 · [GitHub](https://github.com/onehumanbeing/esp32-iphone-agent) · [官网](https://manina.ai?ref=github) · 个人维护 · 中文 README

**用 $7 ESP32-S3 板让 AI 操控真实 iPhone**

开源手机自动化 agent 项目：ESP32-S3 板通过 AirPlay 接收 iPhone 屏幕镜像（眼睛），并以 USB/蓝牙 HID 模拟鼠标键盘（手），配合 iOS App 内的 planner/actor 模型闭环执行任务，无需越狱、Mac 或开发者账号。支持 iPhone 8 及以上（iOS 16.4+）与 Android 6.0+，可接入内置免费线路、Manina API 或任意 OpenAI 兼容视觉端点，另提供 MCP/CLI 供编码 agent 从电脑驱动手机。限制包括 AirPlay 源须为 iPhone/iPad、镜像 480×1040 至多 5 fps。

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

- ESP32-S3 板替代电脑：AirPlay 取屏 + USB/蓝牙 HID 操作
- 支持任意 OpenAI 兼容视觉 API（vLLM/SGLang/llama.cpp/Ollama/云端）
- 提供 MCP server 与 esp32agent CLI，可由 Claude Code/Cursor 等驱动
- 发布 Manina-4B-HD 开源权重（ScreenSpot-v2 mobile 96.81%）

## 适用场景

- 让 AI 在真机上自动完成 App 内任务（如刷课、点选）
- 从 Claude Code/Cursor 里通过 MCP 驱动一台真实 iPhone
- 不想配 Mac/Xcode/WebDriverAgent 的 iOS 自动化
- 用自有视觉模型端点跑手机操作 agent

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16:  An AI agent that uses a real iPhone like a person.
> L84: - **Closed-loop brain (the app).** Decodes frames in the background (with Dynamic Island status), runs planner + ac
> L172: - **Models & prompts:** Any OpenAI-compatible vision API works (`vLLM`, `SGLang`, `llama.cpp`, `Ollama`, cloud API

## 星数曲线

```mermaid
xychart-beta
    title "onehumanbeing/esp32-iphone-agent 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 3556 --> 6055
    line [4131, 4153, 4191, 3764, 4681, 4809, 4850, 4888, 4911, 4950, 4990, 5027, 5067, 5106, 5158, 5189, 5227, 5276, 5340, 5361, 5416, 5458, 5566, 5699, 5796, 5847]
```

2026-10-31 4,131 → 2026-12-04 5,847（+1,716）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e5b55ea44f92` · [字段定义](../../DATASET.md)*
