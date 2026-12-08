# onehumanbeing/esp32-iphone-agent

⭐ 5,960 · Swift · MIT · 推送 2026-12-07 · [GitHub](https://github.com/onehumanbeing/esp32-iphone-agent) · [官网](https://manina.ai/llm?ref=github) · 个人维护 · 中文 README

**用 $7 ESP32 板让 AI 模型操作真实 iPhone**

通过 ESP32-S3 开发板实现 AI 对真实 iPhone 的操作：板子经 AirPlay 接收屏幕镜像（作为眼睛），经 USB/蓝牙 HID 注入点击与滑动（作为手），iPhone 上的配套 App 运行 planner/actor 模型闭环执行任务，无需 Mac、开发者账号或越狱。支持 iPhone 8 至最新机型（iOS 16.4+）及 Android 6.0+，内置免费模型线路或接入任意 OpenAI 兼容视觉端点；另提供 MCP server、CLI（npm 安装）供编码 agent 驱动手机，固件与 iOS App 可从源码构建。限制包括镜像 480×1040@5fps、密码/Apple Pay/DRM 画面不可见等。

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

- ESP32-S3 经 AirPlay 取屏 + USB/蓝牙 HID 模拟点击，替代 Mac+tether 方案
- 任意 OpenAI 兼容视觉端点可用（vLLM/SGLang/llama.cpp/Ollama/云 API）
- 提供 MCP server 与 Manina CLI，供 Claude Code/Cursor 等 agent 驱动手机
- 自研 Manina-4B-HD/Lite 开放权重模型，ScreenSpot-v2 mobile 96.81%

## 适用场景

- 让 AI 自动完成 iPhone 上的应用操作任务
- 通过 MCP 让本地编码 agent 控制真机做端到端测试
- 无 Mac 环境下做 iOS 自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16:  An AI agent that uses a real iPhone like a person.
> L17:  A $7 ESP32-S3 board is its eyes (AirPlay) and hands (USB or Bluetooth HID). No jailbreak, no computer, open source
> L85: - **Closed-loop brain (the app).** Decodes frames in the background (with Dynamic Island status), runs planner + ac

## 星数曲线

```mermaid
xychart-beta
    title "onehumanbeing/esp32-iphone-agent 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3549 --> 6136
    line [3764, 4681, 4809, 4850, 4888, 4911, 4950, 4990, 5027, 5067, 5106, 5158, 5189, 5227, 5276, 5340, 5361, 5416, 5458, 5566, 5699, 5796, 5847, 5880, 5898, 5921, 5921]
```

2026-11-07 3,764 → 2026-12-08 5,921（+2,157）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c6044eb28e4c` · [字段定义](../../DATASET.md)*
