# yes999zc/home-mate

⭐ 131 · Rust · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/yes999zc/home-mate) · [官网](https://harness.fan) · 个人维护 · 中文 README

**给旧智能音箱与ESP32/Android设备装上本地语音大脑**

纯 Rust 编写的边缘语音中枢：hm-core 可完整运行于 ARM64 智能音箱（Echo Dot 2、小米 LX06）内部，或以 Docker 形式部署在 NAS/家庭服务器上，统一管理多种异构网关。提供本地唤醒词（Zipformer KWS + Silero VAD）、全双工实时语音对话、DisplayImage 投屏 API、Web 控制台，以及将复杂任务异步委派给 Household Master Brain Agent（兼容 OpenAI 接口的网关）并通过 Home Assistant 闭环控制家居。128 MB 版 LX06 模式标注为实验性且未经硬件验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hm-core 可 100% 运行在 ARM64 音箱内，无需外部流式服务器
- 按需全双工 S2S 实时语音对话（火山豆包 Realtime 或 OpenAI-Realtime 兼容本地服务）
- 四仓库生态：核心 + Linux/ESP32-S3/Android 网关，Northbound v2 协议
- Master Brain 异步委派长时任务，不阻塞日常语音轮次

## 适用场景

- 把 Echo Dot 2 / 小米音箱改造成本地可控的语音助手
- 用 NAS Docker 中枢同时管理音箱、ESP32 屏显终端和多台 Android 设备
- 通过语音闭环控制 Home Assistant 智能家居
- 多房间音箱唤醒仲裁与设备隔离部署

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L13: **Home Mate (小瑞)** is the next-generation evolution of rui (小瑞), rewritten from scratch in **pure Rust** with a thr
> L16:  - Unlike first-generation `rui`, Home Mate compresses the voice runtime (`hm-core` + Vue 3 Web Console `:8930` + `
> L20:  - Complex long-horizon tasks, cross-tool research, briefings, and fleet diagnostics (`skills/home-mate-fleet`) are

## 星数曲线

```mermaid
xychart-beta
    title "yes999zc/home-mate 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 59 --> 137
    line [65, 77, 99, 113, 117, 124, 127, 129, 130, 131]
```

2026-11-26 65 → 2026-12-06 131（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `628e664a44f3` · [字段定义](../../DATASET.md)*
