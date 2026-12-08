# onehumanbeing/esp32-iphone-agent

⭐ 5,921 · Swift · MIT · 推送 2026-12-06 · [GitHub](https://github.com/onehumanbeing/esp32-iphone-agent) · [官网](https://manina.ai/llm?ref=github) · 个人维护 · 中文 README

**用 $7 ESP32 板让 AI 模型操作真实 iPhone 的 agent**

由三部分组成：ESP32-S3 板作为「眼睛」（接收 iPhone AirPlay 屏幕镜像 H.264 流）与「手」（USB/蓝牙 HID 注入点击滑动），iOS App 作为闭环大脑运行 planner+actor 模型、指针校准与操作回放。无需 Mac、开发者账号或越狱，支持 iOS 16.4+ 与 Android 6.0+，模型可接入内置免费线路或任意 OpenAI 兼容视觉 API，另提供 esp32agent CLI/MCP 服务端供编码 agent 驱动真机。限制：镜像 480×1040/5fps，密码、Apple Pay 等界面不可见。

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

- ESP32-S3 板经 AirPlay 取屏、USB/蓝牙 HID 操控，替代 Mac+Xcode 方案
- 任意 OpenAI 兼容视觉端点可用（vLLM/SGLang/llama.cpp/Ollama/云 API）
- esp32agent CLI 与 MCP 服务端，可被 Claude Code/Cursor 等调用
- 开源 Manina-4B 视觉定位模型与 Midscene E2E 测试适配器

## 适用场景

- 让 AI 在真机 iPhone 上代做应用内任务（如刷课、设置操作）
- 为 iPhone 应用搭建自然语言端到端自动化测试
- 在编码 agent 中通过 MCP 远程操控一部真机

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16:  An AI agent that uses a real iPhone like a person.
> L84: - **Closed-loop brain (the app).** Decodes frames in the background (with Dynamic Island status), runs planner + ac
> L99: |**Vision model**|Built-in free line, Manina API, or any OpenAI-compatible vision endpoint.|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6127dd8166e3` · [字段定义](../../DATASET.md)*
