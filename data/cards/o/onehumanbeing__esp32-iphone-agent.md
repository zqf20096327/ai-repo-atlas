# onehumanbeing/esp32-iphone-agent

⭐ 6,150 · Swift · MIT · 推送 2026-12-13 · [GitHub](https://github.com/onehumanbeing/esp32-iphone-agent) · [官网](https://manina.ai/llm?ref=github) · 组织维护 · 中文 README

**用 $7 ESP32 板让视觉模型操作真 iPhone 的开源 agent**

该项目提供一套硬件+软件方案：ESP32-S3 板通过 AirPlay 接收 iPhone 屏幕镜像作为"眼睛"，通过 USB/蓝牙 HID 注入点击滑动作为"手"，配套 iOS/Android app 运行 planner+actor 模型闭环执行任务。无需 Mac、Xcode、开发者账号或越狱，浏览器一键刷板、TestFlight 装应用即可。模型侧支持内置免费线路、Manina API 或任意 OpenAI 兼容视觉端点，并提供 Locate API、MCP server、CLI 与 Midscene E2E 测试适配。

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

- ESP32-S3 作 AirPlay 眼睛 + USB/蓝牙 HID 手，替代 tether Mac 方案
- 支持内置免费 AI 线路或任意 OpenAI 兼容视觉模型
- 提供 Locate API（返回截图坐标，$0.0003/次）与 MCP server、CLI 接入
- 附 Manina-4B 开放权重模型（ScreenSpot-v2 mobile 96.81%）

## 适用场景

- 让 AI 在真机上自动完成 App 内任务（如多邻国课程）
- 无 Mac/开发者账号环境下做 iPhone UI 自动化
- 通过 MCP/Claude Code 从电脑驱动真 iPhone
- 用 Midscene 跑自然语言 E2E 测试

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16:  An AI agent that uses a real iPhone like a person.
> L70: - **Audio & long runs.** On-device AirPlay audio transcription for listening/voice prompts (how it works), built-in
> L101: - **Closed-loop brain (the app).** Decodes frames in the background (with Dynamic Island status), runs planner + a

## 星数曲线

```mermaid
xychart-beta
    title "onehumanbeing/esp32-iphone-agent 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 4874 --> 6266
    line [4990, 5027, 5067, 5106, 5158, 5189, 5227, 5276, 5340, 5361, 5416, 5458, 5566, 5699, 5796, 5847, 5880, 5898, 5921, 5960, 6054, 6106, 6122, 6136, 6150]
```

2026-11-15 4,990 → 2026-12-15 6,150（+1,160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `ec60ea2d5281` · [字段定义](../../DATASET.md)*
