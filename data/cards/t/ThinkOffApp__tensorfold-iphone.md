# ThinkOffApp/tensorfold-iphone

⭐ 454 · Swift · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/ThinkOffApp/tensorfold-iphone) · 组织维护

**在 iPhone 上离线运行 Qwen4-35B 的语音文字聊天应用**

iOS 应用，在手机本地运行语音与文字聊天，提供五个可选模型（3.5 GB 至约 47 GB），最大支持 Qwen4-35B-A3B。推理由独立的 TensorFold Metal 引擎驱动，仅将激活的 MoE 专家从闪存流式载入内存缓存；语音链路使用 Apple 端上语音识别与合成，全程无服务器与云调用。支持图片问答、Canvas 生成网页、日历/提醒工具调用与 Gmail/Slack 桥接。仓库为 TestFlight beta 应用源码，从源码构建需 Xcode、Zig、开发者账号，且 iPhone 需 8 GB 内存与增内存权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在 8 GB iPhone 上离线运行 Qwen4-35B-A3B（MoE 专家流式加载）
- 端上语音识别与朗读的免提交谈流程
- 模型文件 SHA-256 校验、可断点续传下载，或 USB 拷贝
- 提供各机型实测 tok/s 与峰值内存数据

## 适用场景

- 飞行模式下用手机离线语音对话
- 在手机上读照片、生成小网页或游戏（Canvas）
- 本地模型读取并操作 Gmail、日历、Slack（需确认）

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7:  Offline voice and text chat on iPhone. Choose from five AI models, up to Qwen4-35B, all running on the phone
> L77: No server and no cloud calls: the 35B language model, speech recognition, and spoken replies all run locally on you
> L79: - **On-device voice chat (`Sources/Voice/`):** `SpeechCapture` streams microphone input through Apple's on-device `

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/tensorfold-iphone 星数(近 15 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-29"]
    y-axis "stars" 78 --> 488
    line [112, 197, 305, 356, 390, 414, 424, 432, 433, 438, 441, 446, 449, 454, 454]
```

2026-12-10 112 → 2026-12-29 454（+342）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `227a7004390c` · [字段定义](../../DATASET.md)*
