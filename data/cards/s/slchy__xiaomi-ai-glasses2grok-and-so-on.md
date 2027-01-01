# slchy/xiaomi-ai-glasses2grok-and-so-on

⭐ 43 · Kotlin · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/slchy/xiaomi-ai-glasses2grok-and-so-on) · [官网](https://moe.st/blog/essays/xiaomi-ai-glasses/) · 个人维护 · 中文 README

**让小米 AI 眼镜接入任意大模型的第三方协议 SDK**

面向小米 AI 智能眼镜（M2442G1）的第三方逆向工程项目：提供蓝牙 SPP 协议文档（A5A5 帧头、CRC16-ARC、AES-CTR）、7 模块 Android Kotlin SDK、零依赖 Python 帧解析参考，以及 Compose 示例 App miMoe（伴随、RTMP 直播、Wi-Fi Direct 相册、调试探针）。通过 A2DP/HFP 音频通道把眼镜 mSBC 语音流送至自有云端后端（配套仓库 dsh-pet-wearable），实现自定义语音助手。SDK 未发布 Maven Central，需本地构建；核心模块采用 PolyForm Noncommercial 许可，仅限非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 蓝牙 SPP 协议文档与 7 模块 Kotlin SDK（公开契约层 :core-api 隔离内部引擎）
- miMoe 示例 App：实时听写、RTMP 直播、Wi-Fi Direct 相册同步、adb 探针调试台
- 零依赖 Python L1 帧校验参考（14 项校验）与形式化规约
- 58 项能力矩阵盘点，设备侧与云端 v2 TCP/TLS 协议分离演进

## 适用场景

- 用自己的大模型 API 替换眼镜官方语音助手
- 基于协议 SDK 开发眼镜周边应用（直播、相册同步）
- 研究智能眼镜蓝牙通信协议的实现方式

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: 给小米 AI 智能眼镜（`M2442G1`）接上任意大模型。包含蓝牙 SPP 协议文档、Android Kotlin SDK、Python 帧解析参考，以及配套的 Compose 示例 App **miMoe**。
> L14: 通过眼镜的音频通道（A2DP 放音、HFP 收音），把眼镜的 mSBC 语音流送去自己的后端。
> L140: - 启动时在 `VOICE_PIPELINE=live`（Omni 前台直出、后台异步跑 `dsh` 工具）和 `cascade`（Silero v5 VAD + 进程内 ONNX Smart Turn v3.2 判停 + 流式

## 星数曲线

```mermaid
xychart-beta
    title "slchy/xiaomi-ai-glasses2grok-and-so-on 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 13 --> 45
    line [15, 16, 17, 18, 23, 28, 32, 33, 34, 35, 37, 38, 39, 40, 41, 42, 43, 43]
```

2026-12-03 15 → 2027-01-01 43（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d803cb7b2e22` · [字段定义](../../DATASET.md)*
