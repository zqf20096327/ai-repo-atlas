# onehumanbeing/esp32-iphone-agent

⭐ 6,259 · Swift · MIT · 推送 2026-12-18 · [GitHub](https://github.com/onehumanbeing/esp32-iphone-agent) · [官网](https://manina.ai/llm?ref=github) · 个人维护 · 中文 README

**用 $7 ESP32 板让 AI 模型操作真实 iPhone**

开源的硬件+应用组合：ESP32-S3 板通过 AirPlay 接收 iPhone 屏幕镜像作为"眼睛"，通过 USB/蓝牙 HID 注入点击滑动作为"双手"，配套 iOS/Android 应用运行 planner+actor 模型闭环执行任务，无需 Mac、Xcode、开发者账号或越狱。视觉模型可内置免费线路、Manina API 或任意 OpenAI 兼容端点；提供 /v1/locate 定位 API、MCP 服务器与 CLI（esp32agent、manina），可被 Claude Code、Cursor 等 coding agent 调用。限制：每步需数秒，热点模式消耗蜂窝数据，需另购开发板。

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

- ESP32-S3 板以 AirPlay 取屏 + USB/蓝牙 HID 操控替代电脑串流方案
- 自研 Manina-4B 视觉定位模型，ScreenSpot-v2 mobile 96.81%，另有 /v1/locate 收费 API
- MCP 服务器与 npm CLI，可从 Claude Code/Cursor 等驱动真实 iPhone
- 支持浏览器一键刷写固件与 App Store/Google Play 安装应用

## 适用场景

- 让 AI 代我在真实 iPhone 上完成操作任务
- 对真机上的 App 做自然语言端到端自动化测试
- 无需 Mac 与开发者账号即可搭建手机 agent 环境

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16:  An AI agent that uses a real iPhone like a person.
> L103: - **Closed-loop brain (the app).** Decodes frames in the background (with Dynamic Island status), runs planner + a
> L118: |**Vision model**|Built-in free line, Manina API, or any OpenAI-compatible vision endpoint.|

## 星数曲线

```mermaid
xychart-beta
    title "onehumanbeing/esp32-iphone-agent 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 4991 --> 6374
    line [5106, 5158, 5189, 5227, 5276, 5340, 5361, 5416, 5458, 5566, 5699, 5796, 5847, 5880, 5898, 5921, 5960, 6054, 6106, 6122, 6136, 6150, 6183, 6200, 6231, 6259]
```

2026-11-20 5,106 → 2026-12-19 6,259（+1,153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e765ffecf649` · [字段定义](../../DATASET.md)*
