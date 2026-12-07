# saksham2001/PulseLoopiOS

⭐ 346 · Swift · CC-BY-4.0 · 推送 2026-12-06 · [GitHub](https://github.com/saksham2001/PulseLoopiOS) · 个人维护

**面向平价智能戒指的隐私优先 iOS 健康追踪应用，附可选 AI 教练**

原生 SwiftUI 的 iOS 健康追踪应用，通过蓝牙 LE 直连平价智能戒指（jring、Colmi/Yawell、R10M 等 8 个驱动家族），解码心率、血氧、睡眠分期等专有协议数据，不依赖厂商云与账号，数据经 SwiftData 本地存储。可选 AI 教练以代理循环读取本地指标，执行数据分析、图表生成、长期记忆与健康问答，支持多种托管模型或本地服务器。提供 TestFlight beta、IPA 侧载与 Xcode 源码构建三种获取方式，另设硬件验证状态表并声明与厂商无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BLE 直连戒指并解码专有协议，无厂商云与账号，SwiftData 本地持久化
- 可选 AI 教练：代理循环带数据检索、即时分析、图表生成与长期记忆工具
- 支持 OpenAI、Gemini、OpenRouter、Apple 端侧模型及 Ollama 等 OpenAI 兼容本地服务器
- 覆盖运动记录（心率区间/GPS 轨迹）、营养追踪、Apple Health 导出与 Strava 上传

## 适用场景

- 用自己的手机本地管理平价智能戒指的健康数据
- 基于自身睡眠/心率/活动数据向 AI 教练提问并生成图表
- 将戒指数据导出到 Apple Health 或上传 Strava

## 场景标签

 · 领域:健康/可穿戴设备

## 证据(README 行号)

> L31: PulseLoop is a native iOS health tracker for affordable Bluetooth smart rings,
> L37: PulseLoop talks to the ring directly over Bluetooth LE (no vendor cloud, no
> L63: - **AI Coach** — an agentic loop (OpenAI, Google Gemini, OpenRouter, MiniMax,
> L145: **Not supported:** Oura, Ultrahuman, RingConn, and the SIMSONLAB **LA380-YJ**.

## 星数曲线

```mermaid
xychart-beta
    title "saksham2001/PulseLoopiOS 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 308 --> 349
    line [311, 333, 335, 336, 337, 338, 340, 338, 340, 341, 340, 342, 344, 345, 346, 346]
```

2026-11-07 311 → 2026-12-07 346（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8b88f20ac26e` · [字段定义](../../DATASET.md)*
