# onehumanbeing/esp32-iphone-agent

⭐ 6,519 · Swift · MIT · 推送 2026-12-29 · [GitHub](https://github.com/onehumanbeing/esp32-iphone-agent) · [官网](https://manina.ai/llm?ref=github) · 个人维护 · 中文 README

**用 $7 ESP32 板让 AI 操控真实 iPhone 的开源 agent**

以 ESP32-S3 板替代 Mac/Xcode tether 方案：板子通过 AirPlay（H.264 over TCP :7201）获取屏幕画面作为"眼睛"，通过 USB/蓝牙 HID 注入点击与滑动作为"手"，配套 iOS/Android App 内运行 planner+actor 模型形成闭环（指针校准、屏幕变化验证、步骤回放）。兼容任何 OpenAI 兼容视觉模型或内置免费线路，支持 Siri/快捷方式触发、MCP 服务器与 CLI（esp32agent、manina）。无需越狱、开发者账号或 Mac。限制：每步需数秒，需购买板子，热点模式消耗蜂窝数据。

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

- $7 ESP32-S3 板实现 AirPlay 取屏 + USB/蓝牙 HID 输入，浏览器一键刷写固件
- 支持任意 OpenAI 兼容视觉模型、内置免费 AI 线路或 Manina API
- 提供 MCP 服务器（npx esp32agent mcp）与 Manina CLI 接入编码 agent
- Manina-4B-HD-1.0 开源权重 grounding 模型，附 Locate API

## 适用场景

- 让 AI 在真实 iPhone 上自动完成 App 操作任务
- 为 iOS 应用做自然语言端到端自动化测试（Midscene 集成）
- 从 Cursor/Claude Code 等编码 agent 通过 MCP 驱动手机
- 无 Mac/开发者账号条件下的 iPhone 自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18:  An AI agent that uses a real iPhone like a person.
> L78: For commercial use, use the hosted Manina API or any OpenAI-compatible vision model.
> L113: - **Closed-loop brain (the app).** Decodes frames in the background (with Dynamic Island status), runs planner + a

## 星数曲线

```mermaid
xychart-beta
    title "onehumanbeing/esp32-iphone-agent 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 5471 --> 6614
    line [5566, 5699, 5796, 5847, 5880, 5898, 5921, 5960, 6054, 6106, 6122, 6136, 6150, 6183, 6200, 6231, 6259, 6283, 6311, 6352, 6380, 6400, 6427, 6445, 6456, 6473, 6519]
```

2026-12-01 5,566 → 2026-12-30 6,519（+953）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f6df5604ed9c` · [字段定义](../../DATASET.md)*
