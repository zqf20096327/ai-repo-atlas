# saksham2001/PulseLoopiOS

⭐ 344 · Swift · CC-BY-4.0 · 推送 2026-12-03 · [GitHub](https://github.com/saksham2001/PulseLoopiOS) · 个人维护

**平价智能戒指的原生 iOS 健康追踪器，带可选 AI 教练**

PulseLoop 是面向平价蓝牙智能戒指的原生 iOS 健康追踪应用，通过 BLE 直连戒指解码其私有协议（心率、血氧、步数、睡眠分期等），无厂商云与账号，数据经 SwiftData 本地存储。提供 Today/Vitals/Sleep/Activity 仪表盘、锻炼记录、营养追踪、Apple Health 导出与 Strava 上传。可选 AI 教练以 agent 循环读取用户指标，运行分析、生成图表、维护长期记忆并回答睡眠/心率/活动相关问题。安装方式包括 TestFlight beta、侧载 IPA 或 Xcode 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BLE 直连戒指解码私有协议，无厂商云、无账号
- AI 教练支持 OpenAI、Gemini、OpenRouter、Apple 端侧模型及 Ollama/llama.cpp/vLLM 等自托管服务器
- 支持 8 个戒指驱动家族，含 Colmi R02 系列等型号适配表
- 锻炼记录、营养追踪、Apple Health 导出与 Strava 上传

## 适用场景

- 用几十美元的智能戒指追踪睡眠、心率与活动数据
- 自托管本地 LLM 作为私人健康教练分析我的恢复状况
- 把戒指数据导出到 Apple Health 并上传 Strava

## 场景标签

 · 领域:健康/可穿戴设备

## 证据(README 行号)

> L31: PulseLoop is a native iOS health tracker for affordable Bluetooth smart rings,
> L39: static charts, you get a coach that can read your metrics, run its own
> L63: - **AI Coach** — an agentic loop (OpenAI, Google Gemini, OpenRouter, MiniMax,

## 星数曲线

```mermaid
xychart-beta
    title "saksham2001/PulseLoopiOS 星数(近 16 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 308 --> 347
    line [327, 328, 311, 333, 335, 336, 337, 338, 340, 338, 340, 341, 340, 342, 344, 344]
```

2026-11-01 327 → 2026-12-04 344（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `9298b1dedaf7` · [字段定义](../../DATASET.md)*
